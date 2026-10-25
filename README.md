# TaskGarden

TaskGarden is a task-management web app where completing tasks earns points that grow a virtual plant, a playful take on productivity. Built with a five-person team using React on the front end and Google Firestore on the back end, deployed on Firebase Hosting. It was my first real web app and the project that turned a passing interest in software engineering into a focus I have carried ever since.

TaskGarden was developed in collaboration with Elijah Hall, Daniel Campa, Gillian Breeden, Sandrik Tabidze. The project is best experienced in a 1920x1080 window.

## Firebase configuration

Copy `frontend/taskgardenapp/.env.example` to `frontend/taskgardenapp/.env.local` and fill in your Firebase web app configuration before starting or building the frontend. Keep local environment files out of Git.

Select your Firebase project locally with `firebase use --add` from `frontend/taskgardenapp` before deploying. Do not commit project-specific configuration.
