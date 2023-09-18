# Portfolio

**Table of Contents**
- [Problem](#problem)
- [Objectives](#objectives)
  - [Technical Objectives](#technical-objectives)
  - [Functional Objectives](#functional-objectives)
  - [Personal Objectives](#personal-objectives)
- [Non-Objectives](#non-objectives)
- [Proposed Solution](#proposed-solution)
  - [High-Level Architectural Changes](#high-level-architectural-changes)
  - [Main Changes to the User Interface](#main-changes-to-the-user-interface)
- [Alternative Solutions](#alternative-solutions)

# Problem

The problem we are trying to solve is the modernization of an existing portfolio, originally created in HTML, CSS, and JavaScript only.  
The main goal is to modernize the portfolio using Vue.js, Django, and Docker technologies to make it more dynamic and attractive.

## Objectives

### **Technical Objectives**:

- Modernize the portfolio using Vue.js for an interactive user interface.
- Integrate Django to manage portfolio data and facilitate updates.
- Use Docker for simplified application deployment.

### **Functional Objectives**:

- Clearly present the educational and professional background.
- Showcase completed projects in detail.
- Allow language switching: EN, FR, DE.

### **Personal Objectives**:

- Learn new technologies and gain a deeper understanding of the GitHub environment, including issues, projects, and the wiki.

## Non-Objectives

What is explicitly out of scope for this project:

- Do not include user management features (authentication, etc.).
- Do not integrate complex databases unless necessary for specific projects.

# Proposed Solution

### **High-Level Architectural Changes**

We will modernize the portfolio architecture using Vue.js for the front-end and Django for the back-end. Here are the high-level architectural changes:

- **Front-end**:
  - Use Vue.js to create an interactive user interface.
- **Back-end**:
  - Integrate Django to manage portfolio data and provide APIs.
- **Containerization**:
  - Use Docker for deployment.

### **Main Changes to the User Interface**

The main risks associated with this project are as follows:

- **User Experience Regression**:
  - Modernization could lead to user interface issues.
- **Migration Issues**:
  - Existing data must be migrated to the new data structure.
- **Performance**:
  - The application must remain responsive even with the addition of new features.
- **Deployment**:
  - Docker may introduce deployment challenges.

# Alternative Solutions

We considered several alternative solutions, including the use of other front-end frameworks (React, Angular) and other containerization solutions (Kubernetes).  
We chose Vue.js, Django, and Docker due to their popularity without extensive analysis and comparison between the different solutions mentioned.
