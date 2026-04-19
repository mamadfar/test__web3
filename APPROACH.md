
- TypeScript missing
# Frontend Fixes and Improvements
## Fix for Problem 1: React Component Bug Fix (FE)
### Way 1
I added a query param to the appointmentController to filter appointments by status. Then, I updated the appointmentService to accept a status parameter when fetching appointments. Finally, I modified the PatientDashboard component to fetch only confirmed appointments for the dashboard (in the `/patient/appointments` route, we can fetch all appointments without the status filter)

### Way 2
I added a filter to the setRecentAppointments call in the PatientDashboard component to only include appointments with a status of 'confirmed'. This way, even if we fetch all appointments, only the confirmed ones will be displayed on the dashboard

### My choice
I prefer Way 1 because it reduces the amount of data being fetched from the server, which can improve performance and reduce unnecessary data processing on the client side


## Fix for Problem 2: Form Validation Enhancement (FE)
I could've use:
- Formik or React Hook Form for better form handling and validation, but since we are not using any form libraries, I implemented a simple validation mechanism using state to track touched fields and display error messages accordingly
- Zod or Yup for schema-based validation, but since this is a take home project, I prefer to keep it simple and not introduce additional dependencies
- Regex for validating inputs
- New FormData() state to track form values and errors, and a touched state to track which fields have been interacted with, allowing for more granular control over validation and error display

## Issues
- I was getting 403 (forbidden) error for /api/users?role=doctor endpoint, which is why I couldn't fetch the list of doctors for the appointment booking form. To work around this, I hardcoded a list of doctors in the frontend

## Improvements
- I could've use a Controller and AbortController to handle the API calls in the appointment booking form, allowing for better error handling and cancellation of requests if the component unmounts before the request completes, which can improve the user experience and prevent memory leaks and unnecessary API calls
- I would prefer to use TypeScript for Backend and Frontend
- I would also use Next.js to use server-side rendering and API routes, which can improve performance and simplify the development process by having both frontend and backend in the same codebase
- I would also use Tanstack Query for data fetching and caching, which can simplify the management of server state and improve the performance of the application by reducing unnecessary API calls and providing built-in caching and revalidation mechanisms