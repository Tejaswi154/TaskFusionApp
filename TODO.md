# Jenkins Pipeline Implementation for Fullstack TaskFusion App

## Steps to Complete
- [x] Create Jenkinsfile in root directory with pipeline stages: Checkout, Build Frontend, Build Backend, Integrate, Deploy (local or Docker).
- [x] Update backend/src/main/java/com/klef/fsd/sdp/config/WebConfig.java to add static resource handler for serving frontend files.
- [x] Update backend/src/main/resources/application.properties to add MySQL profile and ensure CORS.
- [ ] Test pipeline: Configure Jenkins job, run build, verify integration and deployment.
- [ ] Optional: Add Docker Compose for full deployment with MySQL, backend, and frontend containers.
