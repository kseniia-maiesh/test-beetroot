# Patches

This folder contains the corrected versions of the files with bugs.

## Files Fixed

### Backend Fixes

1. **`backend/getMyCoursesV2.js`** - Main resolver fix
   - **Changed**: Now uses `getUser(ctx)` to extract user from JWT instead of expecting `args.userId`
   - **Security**: Prevents clients from requesting other users' data
   - **Error handling**: Re-throws errors instead of returning empty array

2. **`backend/logger.js`** - Logger functionality restored
   - **Changed**: Removed early `return;` statement that prevented logging
   - **Result**: Audit logging now works properly

### Frontend Fixes

3. **`frontend/apollo-error-link.js`** - Error visibility improved
   - **Changed**: Regex from `/not/i` to `/already\s+exists/i`
   - **Result**: Critical errors like "Not authorized" are now visible to users

## How to Apply These Patches

Replace the corresponding files in your actual codebase with these corrected versions:

```bash
# Backend
cp patches/backend/getMyCoursesV2.js src/resolvers/studentPart/getMyCoursesV2.js
cp patches/backend/logger.js src/utils/logger.js

# Frontend
cp patches/frontend/apollo-error-link.js src/apollo/error-link.js
```

*(Adjust paths according to your actual project structure)*

## Testing After Applying Patches

1. **Test successful case**:
   - Log in as a student with enrollments
   - Should see course list populated
   - Network tab should show `getMyCoursesV2` returning data

2. **Test error case**:
   - Clear localStorage to remove JWT token
   - Attempt to access dashboard
   - Should see "Not authorized" error in Snackbar
   - Should redirect to login

3. **Verify logging**:
   - Check backend logs for audit trail
   - Errors should now be logged properly

## Verification

After applying these patches:
- ✅ Students can see their enrolled courses
- ✅ Errors are visible to users and developers
- ✅ Audit logging works correctly
- ✅ Security improved (client can't query other users' data)
