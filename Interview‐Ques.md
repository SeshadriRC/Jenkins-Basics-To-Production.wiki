## 4. Common DevOps Interview Questions

**Q1. What happens if the build stage fails?**

The pipeline normally stops executing subsequent stages. The `post { failure { ... } }` block runs to report the failure.

**Q2. How do you store passwords securely in Jenkins?**

Store them in **Jenkins Credentials** and access them using `withCredentials`. Never hardcode passwords in the Jenkinsfile.

**Q3. What is the difference between Declarative and Scripted Pipeline?**

- **Declarative:** Structured syntax with predefined sections such as `pipeline`, `stages`, and `steps`.
- **Scripted:** More flexible Groovy-based syntax using a `node` block and imperative logic.

**Q4. How do you deploy only after a successful build and test?**

Place deployment in a later stage. Jenkins normally proceeds to that stage only if the earlier stages succeed.

**Q5. How do you implement rollback?**

Keep track of the previously deployed image or release version. If deployment or health checks fail, redeploy the known-good version using an explicit rollback procedure.

## 5. Interview Answer

> "I use a Jenkins Declarative Pipeline to automate CI/CD. First, Jenkins checks out source code from Git, builds the application using Maven, and runs unit tests. Then it builds a Docker image, pushes it to a container registry using Jenkins Credentials, and deploys the image to the target environment. I also configure timeouts, build retention, failure handling, and notifications. For production, I include approval gates, health checks, and rollback procedures."
