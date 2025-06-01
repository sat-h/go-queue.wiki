### Q: Are the tasks in "Review Service Boundaries and Dependencies" required to do containerization?

**A:**  
No, these tasks are not the actual containerization steps. They are a prerequisite: reviewing and documenting how your API and Worker services are structured and what dependencies/configuration they require. This ensures you understand what needs to be containerized and how the services interact before writing Dockerfiles or setting up Docker Compose.

---

### Q: How are these review tasks required (indirectly) for containerization?

**A:**  
Reviewing service boundaries and dependencies is required indirectly because:
- You need to know each service’s entrypoint and dependencies to write correct Dockerfiles.
- Identifying environment variables and shared dependencies ensures containers are configurable and portable.
- Understanding service interactions is necessary for Docker Compose networking.
- Knowing service roles helps implement meaningful health/liveness probes.
- Clear boundaries and dependencies make future scaling, monitoring, and Kubernetes deployment easier.

---

### Q: What should I do to complete the "Review Service Boundaries and Dependencies" section?

**A:**
- List the main Go packages/modules each service uses.
- Confirm the entrypoints for both services.
- List all environment variables required by each service.
- Confirm that Redis connection and configuration are not hardcoded.

---

### Q: What questions should I answer to proceed?

**A:**
- Do you already have separate directories or packages for API and Worker?
- Can you share the list of environment variables each service currently uses?
- Is there any shared code (e.g., job structs, Redis logic) between the services? If so, where is it located?