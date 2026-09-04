# Sprint Retrospective 2 (Sprint 2)

**Date/Location/Time:** 4 September at 12:01 AM in Discord voice channel  
**Editor:** Qazi Ibnul Nafis  
**Frequency and Meeting Length:** End of the sprint

---

## Sprint Retrospective Summary

| Name | What Went Well | What Didn't Go Well / Challenges | Action Items for Next Sprint |
|------|----------------|----------------------------------|------------------------------|
| **Abdur Rob Mridha (ARM)** | • Successfully followed TDD (Red → Green → Refactor) approach for both backend and frontend development<br>• Implemented View & Filter Reports functionality with role-based visibility, filtering, sorting, and report details<br>• Successfully integrated frontend services with backend using existing Axios and authentication flow<br>• Maintained Airbnb JavaScript Standard, JSDoc, MVC structure, and Jest testing while extending Sprint 1 functionality | • Understanding existing authentication, role-based access, and Sprint 1 architecture took more time than expected<br>• Some initial tests failed because planned implementation and actual codebase structure/response format were slightly different<br>• Frontend integration required extra effort due to differences in API response structure, authentication state, and component behavior<br>• Regression testing and integration with Sprint 1 required careful checking to ensure existing features were not affected | • Review existing architecture, API flow, and role permissions before starting implementation<br>• Align test cases with actual implementation and maintain clear API contract before development<br>• Define and verify frontend-backend API contracts early and use consistent response structures<br>• Perform continuous integration and regression testing after each major feature instead of leaving it mainly for sprint end |
| **Tamjidul Islam Mohim (TIM)** | • Followed strong TDD approach by writing tests first, validating expected failures, then implementing functionality<br>• Maintained disciplined commits focused and meaningful, each clearly reflecting a specific change<br>• Refined and standardized confusing naming carried over from Sprint 1 before building new functionality<br>• Made effective use of existing database design by reusing structures like `audit_logs` and `assignment_History`, avoiding unnecessary tables | • Changed model name from `AssignmentHistory` to `IncidentQuery` to keep model queries for 2 sprints in one file, resulting in extra work updating imports and test mocks<br>• Test numbering became less clear as sprint scope changed; tracking tests by functionality would have been more effective<br>• Initially missed two tests because they were placed in another test file, making it harder to track overall test coverage | • Complete final code review and static analysis<br>• Address any remaining issues and ensure backend is ready for final release<br>• Focus on developing and integrating frontend to complete the overall system |
| **Qazi Ibnul Nafis (QIN)** | • Delivered Visitor Entry/Exit module following strict TDD practices with complete backend logic, fully wired UI, and 100% test coverage including complex date and category filters<br>• Merged 5 feature branches into `test/sprint-2-integration`, navigating merge conflicts without losing functionality<br>• CI/CD pipeline enhancements with GitHub Actions now fully operational for integration branches<br>• Frontend lockfile fixes for smoother automated builds<br>• Quickly mapped missing route connections and fixed 0-byte files during integration | • Global CSS classes like generic table styles overlapping across modules, causing UI alignment difficulties<br>• Static code analyzer (Airbnb ESLint) conflicts with snake_case database column names, requiring extra cleanup<br>• CI test runner failures from duplicate mock data and placeholder test files, even though individual features worked fine and TDD was consistently followed | • Run `npm test` and `npm run lint` locally before PRs to keep CI green<br>• Adopt scoped styling strategy like CSS modules or unique class naming conventions<br>• Replace blank test files with `test.todo('coming soon')` to prevent Jest crashes<br>• Standardize ES6 aliases like `const { start_date: startDate } = req.body;` to satisfy static code analyzer while keeping database queries clean and simple |
| **Asha Akter (AA)** | *(No entry provided)* | *(No entry provided)* | *(No entry provided)* |
| **Mymuna Islam (MI)** | • Followed TDD for Guard Attendance feature, writing tests first for both backend (check-in/check-out, daily summary, guard history) and frontend pieces<br>• Integrated branch with sprint 1 integration branch for testing purposes with no mishaps<br>• JSDocs, MVC, and Airbnb JavaScript Standard were strictly maintained | • Not all tests were passing by the end of the sprint, although the test file can still be modified and improved<br>• Electricity issue caused inability to stop Toggl properly at one point<br>• Backend needs more testing to ensure different cases and errors are properly covered | • Complete and fix remaining test cases for Guard Attendance feature<br>• Add more backend testing<br>• Ensure testing is done more thoroughly before the end of the sprint to allow enough time to identify and fix remaining issues |
| **Jannatul Ferdousi (JF)** | • Followed TDD for Role-Based Access Control & Admin User Management feature — wrote test cases first for admin API (create user, role update, deactivate/reactivate, access control), then implemented controller and routes<br>• All 8 test cases are passing<br>• Reused existing auth and role middleware from Sprint 1 instead of duplicating logic<br>• Deactivated-user check was already in place from shared auth flow, saving work | • Serious issue where several core backend files (middleware, models, routes, controllers) became empty in local branch, breaking the app completely<br>• Took a long time to trace and fix by pulling correct versions from integration branch<br>• This ate up most of the sprint time before starting proper feature development<br>• Started TDD later than planned, commit history got messy while fixing file issues<br>• Frontend work for this feature is still in progress and not fully complete by end of sprint | • Verify that core files actually have content right after pulling/switching branches, instead of assuming everything is intact<br>• Keep commits cleaner by double-checking working directory before committing, especially after branch syncs<br>• Finish the frontend (user management UI) early in the next sprint instead of leaving it till the end<br>• Allocate dedicated time for full end-to-end testing before the sprint closes |

---

## Key Takeaways

### What Went Well
- Strong adherence to TDD (Red → Green → Refactor) across all team members
- Consistent maintenance of Airbnb JavaScript Standard, JSDoc, and MVC structure
- Successful integration of multiple feature branches with minimal conflicts
- Effective reuse of existing database structures and middleware

### Challenges Identified
- Architecture understanding and onboarding time for new features
- API contract mismatches between frontend and backend
- CI/CD failures due to linting, test files, and duplicate mocks
- Unexpected file corruption issues during branch operations
- CSS global styling conflicts affecting UI

### Action Items Summary
1. **Review architecture** before starting new features
2. **Define API contracts early** with consistent response structures
3. **Run tests and linting locally** before creating PRs
4. **Adopt scoped CSS** to prevent style conflicts
5. **Verify file integrity** after branch switches
6. **Perform continuous integration testing** rather than at sprint end
7. **Complete frontend work earlier** in the sprint cycle
8. **Replace blank test files** with `test.todo()` to prevent Jest crashes

---

