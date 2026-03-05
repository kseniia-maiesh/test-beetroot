# Bug Analysis: Students Cannot See Their Courses

## Executive Summary

I identified **3 critical bugs** that work together to create a silent failure:

1. **Missing userId Parameter**: Frontend doesn't send `userId`, backend expects it
2. **Silent Error Suppression**: Error link filters out "Not authorized" type errors
3. **Error Masking in Logger**: Backend logger returns early, preventing proper error logging

These bugs combine to create a scenario where:
- The backend query fails silently (empty userId → no results)
- No errors are visible to users or developers
- The system appears to work (login succeeds, UI loads) but returns empty course lists

---

## Debugging Process

### Step 1: Analyzed the Data Flow

Based on the architecture documentation, I traced the request flow:
```
Frontend (studentPartQuery.js) 
  → Apollo Client (apolloClient.js)
  → Backend (getMyCoursesV2.js)
  → Database query with WHERE user.id = ???
```

### Step 2: Compared Frontend Query vs Backend Resolver

**Frontend Query** (`snippets/frontend/studentPartQuery.js`):
```graphql
query getMyCourses {
  getMyCoursesV2 {
    # No arguments passed!
    id
    user { ... }
    # ...
  }
}
```

**Backend Resolver** (`snippets/backend/getMyCoursesV2.js`):
```javascript
async function getMyCoursesV2(parent, args, ctx, info) {
  const userId = args.userId || '';  // ❌ Expects userId from args!
  
  const userStatuses = await ctx.db.query.userStatuses({
    where: {
      user: { id: userId },  // ❌ Queries with empty string if userId not provided
      // ...
    }
  });
}
```

**Root Cause #1 Identified**: The frontend sends NO arguments, but the backend expects `args.userId`. When `args.userId` is undefined, it defaults to empty string `''`, causing the database query to search for `user.id = ''`, which returns no results.

### Step 3: Checked Authentication Architecture

According to `ARCHITECTURE.md`:
> "Backend resolvers call getUser(ctx) to extract the authenticated user from the JWT"

The resolver **should** be using `getUser(ctx)` to get the current user's ID from the JWT token, not expecting it from client arguments. This is a security issue too - clients should not be able to specify which user's courses to fetch!

### Step 4: Investigated Why No Errors Were Visible

**Error Link** (`snippets/frontend/apollo-error-link.js`):
```javascript
const errorLink = onError(({ graphQLErrors, networkError }) => {
  if (graphQLErrors) {
    graphQLErrors.forEach(({ message }) => {
      // ❌ Suppresses errors containing "not"!
      if (/not/i.test(message)) {
        return;  // Skip errors like "Not authorized", "userId not provided", etc.
      }
      eventBus.dispatch('globalErrorEvent', { message });
    });
  }
});
```

**Root Cause #2 Identified**: The error link suppresses any error message containing the word "not" (case-insensitive). This would hide:
- "Not authorized"
- "userId not found"
- "Could not fetch courses"
- Any similar error message

### Step 5: Checked Backend Error Handling

**Resolver Try-Catch** (`snippets/backend/getMyCoursesV2.js`):
```javascript
try {
  const userStatuses = await ctx.db.query.userStatuses(/* ... */);
  return userStatuses;
} catch (error) {
  insertErrorLog({ /* ... */ });
  return [];  // ❌ Returns empty array instead of throwing
}
```

The resolver catches all errors and returns an empty array instead of re-throwing. This masks the actual error from the client.

**Logger Issue** (`snippets/backend/logger.js`):
```javascript
export async function insertLog(data, ctx) {
  console.log('LOGGGER ===> ');
  
  return;  // ❌ Early return! Code below never executes
  
  // get user info
  const usrLogInfo = await getUser(ctx);  // Never reached!
  // ... rest of logging code
}
```

**Root Cause #3 Identified**: The logger has an early `return;` statement that prevents it from actually logging errors. This means even though the resolver calls `insertErrorLog()`, nothing gets logged.

### Step 6: Confirmed the Bug Combination

The perfect storm:
1. Frontend sends no `userId` → Backend gets empty string
2. Database query with `user.id = ''` → Returns empty array (valid response, no error)
3. Empty array returned → No GraphQL error generated
4. Even if there was an error → Error link would suppress it (contains "not")
5. Even if it reached the logger → Logger returns early and doesn't log

---

## Root Causes

### Bug #1: Incorrect User Identification Pattern
**File**: `snippets/backend/getMyCoursesV2.js`

**Problem**: 
- The resolver expects `userId` from client arguments: `const userId = args.userId || '';`
- The frontend doesn't send this argument
- This violates the architecture pattern documented in `ARCHITECTURE.md` and `getUser.js`

**Why It's Wrong**:
- Security issue: Clients shouldn't specify which user's data to fetch
- The JWT token already contains the user's identity
- Other resolvers use `getUser(ctx)` to extract user from JWT

**Result**: Query executes with `userId = ''`, returning no enrollments.

### Bug #2: Overly Aggressive Error Filtering
**File**: `snippets/frontend/apollo-error-link.js`

**Problem**:
```javascript
if (/not/i.test(message)) {
  return;  // Suppresses the error
}
```

**Why It's Wrong**:
- The regex `/not/i` matches any error containing "not" (case-insensitive)
- This is too broad and hides critical errors like:
  - "Not authorized"
  - "User not found"  
  - "Cannot fetch data"
- Users see no error message, making debugging impossible

**Result**: Even if the backend threw a proper error, users would never see it.

### Bug #3: Broken Error Logging
**File**: `snippets/backend/logger.js`

**Problem**:
```javascript
export async function insertLog(data, ctx) {
  console.log('LOGGGER ===> ');
  return;  // ❌ Code after this never executes!
  
  const usrLogInfo = await getUser(ctx);
  // ... actual logging code
}
```

**Why It's Wrong**:
- The early `return;` statement was likely added during debugging and never removed
- All logging code below it is unreachable
- Errors go completely untracked

**Result**: No audit trail of errors, making production debugging impossible.

---

## Why This Combination Is Hard to Detect

This bug is particularly insidious because:

1. **No visible errors**: The error link suppresses them, and the empty array is a "valid" response
2. **Partial functionality works**: Login succeeds, UI loads, student name displays
3. **No console errors**: The try-catch swallows exceptions, logger doesn't log them
4. **Database has correct data**: Direct DB queries show enrollments exist
5. **Only one specific flow broken**: Admin panel works (probably uses different query)
6. **Silent failure**: System degrades gracefully with no indication of what's wrong

A developer might think:
- "Maybe the student has no courses?" → But DB shows enrollments
- "Maybe a caching issue?" → But fetch policy is 'no-cache'  
- "Maybe authentication failed?" → But student name appears in UI
- "Maybe database query is wrong?" → But admin panel works

Without looking at the Network tab to see the actual GraphQL response, or stepping through the code, the root cause is nearly invisible.

---

## Proposed Fixes

### Fix #1: Use getUser(ctx) for Authentication
**File**: `snippets/backend/getMyCoursesV2.js`

```diff
--- SEARCH
async function getMyCoursesV2(parent, args, ctx, info) {
  const userId = args.userId || '';

  try {
=======
async function getMyCoursesV2(parent, args, ctx, info) {
  try {
    // Extract authenticated user from JWT token (not from client args!)
    const user = await getUser(ctx);
    
    if (!user || !user.id) {
      throw new Error('Not authorized');
    }
    
    const userId = user.id;

+++++++ REPLACE
```

**Explanation**:
- Uses `getUser(ctx)` to extract user from JWT (follows established pattern)
- Validates user exists before proceeding
- Removes security vulnerability (client can't request other users' data)
- Throws proper error if not authenticated

### Fix #2: Fix Error Suppression Logic
**File**: `snippets/frontend/apollo-error-link.js`

```diff
--- SEARCH
const errorLink = onError(({ graphQLErrors, networkError }) => {
  if (graphQLErrors) {
    graphQLErrors.forEach(({ message }) => {
      // Suppress known non-critical messages handled by specific components
      if (/not/i.test(message)) {
        return;
      }
      eventBus.dispatch('globalErrorEvent', { message });
    });
  }
=======
const errorLink = onError(({ graphQLErrors, networkError }) => {
  if (graphQLErrors) {
    graphQLErrors.forEach(({ message }) => {
      // Suppress only specific known messages handled by custom UI components
      // (e.g., "Email already exists" shows WelcomeBackDialog instead)
      if (/already\s+exists/i.test(message)) {
        return;
      }
      eventBus.dispatch('globalErrorEvent', { message });
    });
  }
+++++++ REPLACE
```

**Explanation**:
- Changes regex from `/not/i` to `/already\s+exists/i`
- Now only suppresses the specific "already exists" case mentioned in `Snackbar.jsx` comments
- Critical errors like "Not authorized" will now be visible
- More precise filtering that doesn't hide important errors

**Alternative approach** (if you need to suppress multiple specific patterns):
```javascript
const SUPPRESSED_ERROR_PATTERNS = [
  /already\s+exists/i,
  /email\s+is\s+registered/i,
  // Add other specific patterns as needed
];

const errorLink = onError(({ graphQLErrors, networkError }) => {
  if (graphQLErrors) {
    graphQLErrors.forEach(({ message }) => {
      // Check if error matches any suppressed pattern
      const shouldSuppress = SUPPRESSED_ERROR_PATTERNS.some(pattern => 
        pattern.test(message)
      );
      
      if (shouldSuppress) {
        return;
      }
      
      eventBus.dispatch('globalErrorEvent', { message });
    });
  }
  // ... networkError handling
});
```

### Fix #3: Remove Early Return from Logger
**File**: `snippets/backend/logger.js`

```diff
--- SEARCH
export async function insertLog(data, ctx) {
  console.log('LOGGGER ===> ');

  return;

  // get user info
  const usrLogInfo = await getUser(ctx);
=======
export async function insertLog(data, ctx) {
  console.log('LOGGGER ===> ');

  // get user info
  const usrLogInfo = await getUser(ctx);
+++++++ REPLACE
```

**Explanation**:
- Removes the early `return;` statement
- Allows logging code to execute
- Restores audit trail functionality

---

## Additional Improvements for Production

While the above fixes resolve the immediate bug, here are additional improvements I'd recommend:

### 1. Add Input Validation & Better Error Messages
```javascript
async function getMyCoursesV2(parent, args, ctx, info) {
  try {
    const user = await getUser(ctx);
    
    if (!user) {
      throw new Error('Authentication required. Please log in again.');
    }
    
    if (!user.id) {
      throw new Error('Invalid user session. Please log in again.');
    }
    
    const userId = user.id;
    
    // ... rest of resolver
  } catch (error) {
    // Log error with more context
    insertErrorLog({
      logAction: 'READ',
      error,
      ctx,
      title: 'getMyCoursesV2',
      meta: { userId: user?.id, operation: 'fetchCourses' },
    });
    
    // Re-throw error so client can handle it properly
    throw error;
  }
}
```

### 2. Add GraphQL Schema Validation
Ensure the schema doesn't accept `userId` as an argument:
```graphql
type Query {
  # No userId argument - it comes from JWT
  getMyCoursesV2: [UserStatus!]!
}
```

### 3. Improve Error Monitoring
- Set up Sentry or similar error tracking
- Add structured logging with correlation IDs
- Create dashboard for monitoring auth failures
- Alert on sudden spike in empty course list views

### 4. Add Frontend Error Boundary
```javascript
class ErrorBoundary extends React.Component {
  componentDidCatch(error, errorInfo) {
    // Log to error tracking service
    console.error('React Error Boundary caught:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return <div>Something went wrong. Please refresh the page.</div>;
    }
    return this.props.children;
  }
}
```

### 5. Add Health Check Endpoint
```javascript
// Backend health check
app.get('/health', async (req, res) => {
  try {
    // Test database connectivity
    await db.query.users({ first: 1 });
    res.json({ status: 'ok', timestamp: new Date().toISOString() });
  } catch (error) {
    res.status(500).json({ status: 'error', message: error.message });
  }
});
```

### 6. Add Integration Tests
```javascript
describe('getMyCoursesV2', () => {
  it('returns courses for authenticated user', async () => {
    const token = generateTestToken({ userId: 'test-user-123' });
    const result = await graphqlRequest(GET_MY_COURSES_QUERY, {}, token);
    
    expect(result.data.getMyCoursesV2).toHaveLength(2);
    expect(result.errors).toBeUndefined();
  });
  
  it('throws error for unauthenticated request', async () => {
    const result = await graphqlRequest(GET_MY_COURSES_QUERY, {}, null);
    
    expect(result.errors).toBeDefined();
    expect(result.errors[0].message).toContain('Not authorized');
  });
});
```

### 7. Add Network Tab Debugging Helper
Add a development-only GraphQL debugging panel:
```javascript
if (process.env.NODE_ENV === 'development') {
  window.__APOLLO_CLIENT__ = client;
  console.log('Apollo Client available at window.__APOLLO_CLIENT__');
}
```

### 8. Improve Error Link with Logging
```javascript
const errorLink = onError(({ graphQLErrors, networkError, operation }) => {
  // Log all errors in development
  if (process.env.NODE_ENV === 'development') {
    console.group(`GraphQL Error in ${operation.operationName}`);
    console.log('GraphQL Errors:', graphQLErrors);
    console.log('Network Error:', networkError);
    console.log('Operation:', operation);
    console.groupEnd();
  }
  
  // Send to error tracking in production
  if (process.env.NODE_ENV === 'production' && graphQLErrors) {
    graphQLErrors.forEach(error => {
      Sentry.captureException(error, {
        contexts: {
          graphql: {
            operationName: operation.operationName,
            variables: operation.variables,
          }
        }
      });
    });
  }
  
  // ... existing error display logic
});
```

---

## Testing the Fix

After applying the fixes, test with these steps:

1. **Verify the fix works**:
   - Log in as a test student
   - Check Network tab → should see `getMyCoursesV2` query
   - Response should contain course data
   - Dashboard should display courses

2. **Verify error handling**:
   - Remove JWT token from localStorage
   - Refresh page
   - Should see "Not authorized" error in Snackbar
   - Should redirect to login page

3. **Verify logging**:
   - Check backend logs for audit trail
   - Trigger an error (e.g., database connection issue)
   - Verify error appears in logs with user context

---

## Summary

**Issues Found**: 3 critical bugs

**Root Cause**: Backend resolver expects `userId` from client arguments, but frontend doesn't send it. Should use `getUser(ctx)` to extract from JWT instead.

**Why Silent**: Error suppression in frontend + error masking in backend + broken logger = no visible errors

**Impact**: All students affected, complete feature failure, zero visibility into the problem

**Priority**: Critical - affects all users, data exists but inaccessible

**Estimated Fix Time**: 30 minutes (code changes + testing)

**Deployment Risk**: Low - fixes follow existing patterns, improve security, backward compatible
