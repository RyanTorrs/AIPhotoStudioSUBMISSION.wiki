# Screenshots of commits:
## These are commits made to the Front End Repository.

<img width="1297" height="623" alt="commit 1" src="https://github.com/user-attachments/assets/7ee0878b-c919-432a-8fb3-f3bae5816d4e" />
<img width="1103" height="1175" alt="commit 2" src="https://github.com/user-attachments/assets/969b9638-d8e1-46b7-90ef-cb2d1283f01e" />


## These are commits made to the Back End Repository.

<img width="1288" height="735" alt="commit 3" src="https://github.com/user-attachments/assets/690b280b-d81d-4011-b204-d97038fdc00d" />
<img width="1240" height="1231" alt="commit 4" src="https://github.com/user-attachments/assets/0aa8ca92-c5c2-4193-a3eb-0f39dba4ec0a" />

# Screenshots of issue board:
## These two Screenshots come from the Front end Github repo which was reused and built upon from Project 1, you can tell since there are commits from September in there still. 

<img width="677" height="338" alt="1" src="https://github.com/user-attachments/assets/06a9e561-8f10-4428-b533-dea3a43547de" />
<img width="536" height="253" alt="2" src="https://github.com/user-attachments/assets/95e2f9a4-fb3b-4452-acc6-7771fe8ee913" />

## These screenshots were taken from the "project 2" repository that we used to put the backend and agents code into. Some of the issues as of making this repository have not been closed. This is due to this repository technically being an issue that needs closing still. 
<img width="878" height="707" alt="3" src="https://github.com/user-attachments/assets/8ec00415-4b31-4c8d-9258-8e161e13bbcc" />
<img width="876" height="707" alt="4" src="https://github.com/user-attachments/assets/780acd90-6b49-4939-990a-300adbda30a0" />
<img width="878" height="325" alt="5" src="https://github.com/user-attachments/assets/73b979ba-c763-4f73-966e-dce283bc3c45" />

# Each major code file and their functions:

## Application and shared components
`Pintrest/pintrest/index.html` — Provides the HTML page into which the React application is loaded.
* `Pintrest/pintrest/src/main.jsx` — Initializes the React app, sets up authentication context and analytics, and mounts the application.
* `Pintrest/pintrest/src/App.jsx` — Defines the application’s page routes, protected account routes, and page-view analytics behavior.
* `Pintrest/pintrest/src/App.css` — Provides application-level styles shared across the main interface.
* `Pintrest/pintrest/src/index.css` — Defines the global styles and base layout for the frontend.
- `Pintrest/pintrest/src/integrated.css` — Provides additional shared styling used to integrate the application’s interface.
- `Pintrest/pintrest/src/components/SiteLayout.jsx` — Renders the shared page layout, navigation, and account controls around the application’s pages.
- `Pintrest/pintrest/src/components/SiteLayout.css` — Styles the shared site layout, navigation, and its responsive visual elements.
- `Pintrest/pintrest/src/components/PhotoWorkflow.jsx` — Coordinates the photo creation workflow, including Google Photos, photo and audio input, processing, and user feedback.
- `Pintrest/pintrest/src/components/PhotoWorkflow.css` — Styles the photo workflow interface and its responsive layouts.
- `Pintrest/pintrest/src/components/ArtworkForm.jsx` — Provides the artwork and editing form used to collect a user’s image and creation instructions.
- `Pintrest/pintrest/src/components/ArtworkForm.css` — Styles the artwork form and its controls.
- `Pintrest/pintrest/src/components/CreationCard.jsx` — Displays a creation preview and summary card that links to its detail page.
- `Pintrest/pintrest/src/components/AuthShell.jsx` — Provides a shared layout for authentication pages.
- `Pintrest/pintrest/src/components/AuthShell.css` — Styles the shared authentication-page layout.


## Authentication
- `Pintrest/pintrest/src/auth/AuthContext.jsx` — Manages Firebase authentication state and exposes sign-in, registration, password-reset, and sign-out actions.
- `Pintrest/pintrest/src/auth/authContextStore.js` — Creates the React context used to share authentication state across the frontend.
- `Pintrest/pintrest/src/auth/authErrorMessage.js` — Converts Firebase authentication errors into messages users can understand.
- `Pintrest/pintrest/src/auth/firebaseClient.js` — Initializes the Firebase client and Firebase Authentication using frontend configuration.
- `Pintrest/pintrest/src/auth/ProtectedRoute.jsx` — Restricts selected routes to signed-in users and redirects other users to sign in.
- `Pintrest/pintrest/src/auth/useAuth.js` — Provides a hook for components to access the current authentication context.


## Pages
- `Pintrest/pintrest/src/pages/LandingPage.jsx` — Presents the application’s landing page and directs users into the photo workflow.
- `Pintrest/pintrest/src/pages/LandingPage.css` — Styles the landing page and its main call-to-action layout.
- `Pintrest/pintrest/src/pages/AboutPage.jsx` — Displays information about the application and its creative-use principles.
- `Pintrest/pintrest/src/pages/AboutPage.css` — Styles the About page content and layout.
- `Pintrest/pintrest/src/pages/ContactPage.jsx` — Displays the contact form and prepares a user-facing email response.
- `Pintrest/pintrest/src/pages/ContactPage.css` — Styles the contact page and its form.
- `Pintrest/pintrest/src/pages/PrivacyPolicyPage.jsx` — Displays the application’s privacy policy and information about user data.
- `Pintrest/pintrest/src/pages/PrivacyPolicyPage.css` — Styles the privacy policy page.
- `Pintrest/pintrest/src/pages/LoginPage.jsx` — Provides email/password and Google sign-in forms.
- `Pintrest/pintrest/src/pages/LoginPage.css` — Styles the login page.
- `Pintrest/pintrest/src/pages/RegisterPage.jsx` — Provides the account-registration form and submits new users through the authentication context.
- `Pintrest/pintrest/src/pages/ForgotPasswordPage.jsx` — Lets users request a password-reset email.
- `Pintrest/pintrest/src/pages/AccountPage.jsx` — Displays the signed-in user’s saved creations and supports browsing and filtering them.
- `Pintrest/pintrest/src/pages/AccountPage.css` — Styles the account dashboard and its creation list.
- `Pintrest/pintrest/src/pages/CreationDetailPage.jsx` — Loads and displays a selected creation’s details and media, and provides creation-management actions.
- `Pintrest/pintrest/src/pages/CreationDetailPage.css` — Styles the creation detail view and its media presentation.


## Frontend services and utilities
- `Pintrest/pintrest/src/services/api.js` — Sends authenticated requests from the frontend to the Express API and handles API responses.
- `Pintrest/pintrest/src/services/agentWorkflow.js` — Submits photo and audio workflow requests to the backend and tracks workflow-start analytics.
- `Pintrest/pintrest/src/services/analytics.js` — Initializes Google Analytics and records page-view and workflow events.
- `Pintrest/pintrest/src/services/creations.js` — Provides frontend API functions for listing, retrieving, updating, and deleting saved creations.
- `Pintrest/pintrest/src/services/googlePhotos.js` — Provides frontend API functions for Google Photos authorization, connection status, picker sessions, importing, and export.
- `Pintrest/pintrest/src/services/mediaUpload.js` — Handles media upload requests from the frontend to the backend.
- `Pintrest/pintrest/src/utils/creation.js` — Provides formatting and conversion helpers for creation data and timestamps.


## Backend


## Express API
- `project-2mongo/src/app.js` — Configures the Express application, middleware, API routes, static frontend serving, and error handling.
- `project-2mongo/src/server.js` — Loads server configuration and starts the Express application on the configured port.
- `project-2mongo/src/index.js` — Exports the Express application for runtime and deployment entry points.
- `project-2mongo/src/config/env.js` — Loads and validates environment-based application settings.
- `project-2mongo/src/config/cors.js` — Configures cross-origin request handling for approved frontend origins.
- `project-2mongo/src/config/firebase.js` — Initializes Firebase Admin services, including Authentication, Firestore, and Cloud Storage.
- `project-2mongo/src/routes/firestoreRoutes.js` — Defines authenticated API routes for user data, creations, media, and Google Photos operations.
- `project-2mongo/src/routes/agentWorkflowRoutes.js` — Defines the authenticated route for starting an AI agent workflow.
- `project-2mongo/src/controllers/firestoreController.js` — Handles API requests for user profiles and creation records stored in Firestore.
- `project-2mongo/src/controllers/agentWorkflowController.js` — Validates workflow ownership and media, coordinates uploads and downloads, and invokes the ADK workflow.
- `project-2mongo/src/services/firestoreService.js` — Implements Firestore operations for user and creation records.
- `project-2mongo/src/services/mediaStorageService.js` — Manages secure upload and download access for images and audio in Cloud Storage.
- `project-2mongo/src/services/googlePhotosService.js` — Implements Google Photos OAuth, picker sessions, photo import/export, and secure token handling.
- `project-2mongo/src/services/adkAgentService.js` — Authenticates and sends workflow requests from the Express API to the separately deployed ADK service.
- `project-2mongo/src/services/analyticsService.js` — Sends server-side workflow events to Google Analytics 4 through its Measurement Protocol.
- `project-2mongo/src/services/cloudLoggingService.js` — Writes structured records of external API calls to Google Cloud Logging.
- `project-2mongo/src/services/adminAccessService.js` — Determines whether an authenticated user has configured administrator access.


## Express middleware and validation
- - `project-2mongo/src/middleware/asyncHandler.js` — Forwards errors from asynchronous route handlers to the Express error handler.
- `project-2mongo/src/middleware/errorHandler.js` — Defines API errors and formats consistent error responses for clients.
- `project-2mongo/src/middleware/notFound.js` — Converts unmatched API requests into a standardized not-found error.
- `project-2mongo/src/middleware/requestId.js` — Assigns or validates a request ID and returns it in the response headers.
- `project-2mongo/src/middleware/requireFirebaseUser.js` — Verifies Firebase ID tokens and attaches the authenticated user to the request.
- `project-2mongo/src/middleware/requireAdminUser.js` — Blocks requests from authenticated users who do not have administrator access.
- `project-2mongo/src/middleware/validateAgentWorkflow.js` — Validates agent-workflow input and required user consent before processing.
- `project-2mongo/src/middleware/validateBody.js` — Ensures a request contains a valid JSON object body.
- `project-2mongo/src/middleware/validateCreation.js` — Validates creation data and creation-list query parameters.
- `project-2mongo/src/middleware/validateCreationReview.js` — Validates approval or revision requests for generated creations.
- `project-2mongo/src/middleware/validateMediaUpload.js` — Validates media-upload metadata and permitted media types.
- `project-2mongo/src/middleware/validateTranscription.js` — Validates edited audio transcripts before they are saved.
- `project-2mongo/src/models/creationValidation.js` — Defines validation rules for creation records and list filters.
- `project-2mongo/src/models/imageValidation.js` — Checks and normalizes uploaded image data and image formats.
- `project-2mongo/src/models/mediaValidation.js` — Defines supported media types, size limits, and media metadata validation.


## Google ADK and Gemini service
- `project-2mongo/agents/server.py` — Runs the FastAPI service that receives authenticated workflow requests and executes the ADK agent.
- `project-2mongo/agents/pinboard_agents/agent.py` — Defines the sequential Google ADK agents and tools for photo analysis, image editing, review, and publication preparation.
- `project-2mongo/agents/pinboard_agents/tools/gemini_client.py` — Creates asynchronous Gemini API clients using the configured Google Cloud credentials.
- `project-2mongo/agents/pinboard_agents/tools/gemini_tools.py` — Implements Gemini photo analysis, edited-image generation, output review, and a limited automated revision.
- `project-2mongo/agents/pinboard_agents/tools/media_tools.py` — Retrieves trusted media and processes audio instructions, including transcription through Gemini.
- `project-2mongo/agents/pinboard_agents/tools/model_logging.py` — Records structured Gemini request outcomes and timing data in Google Cloud Logging.
- `project-2mongo/agents/pinboard_agents/__init__.py` — Exposes the ADK agent package for Python imports.
- `project-2mongo/agents/pinboard_agents/tools/__init__.py` — Marks the agent tools directory as a Python package.
