# CAFF Webshop
## Product description
The product is an open source online service which stores user generated content. The service is able to host the content for end users. The content are CAFF (CrySyS Animated File Format) files along with user written comments.

## Requirements
### Functional requirements
The customer has the following functional requirements for the product:
* Users shall be able to register and log in.
* Users shall upload, download and browse CAFF files.
* Users shall comment on CAFF files.
* Special users with administrator priviliges shall exist.
* Administrators shall delete and modify the stored content.
* The service shall be able to parse CAFF files.
* The CAFF parser shall be implemented in C/C++ language for performance reasons.
* A preview shall be generated and presented for the CAFF files through the service.
* A web/mobile client application shall be created for the end users.

### Use cases
Based on the functional requirements, the following user types and use cases can be defined:
- **Unauthenticated users**
  * Can register
  * Can log in
- **(Authenticated) Users**
  * Can upload CAFF files
  * Can browse CAFF files
  * Can view the preview of CAFF files
  * Can download CAFF files
  * Can view the comments for CAFF files
  * Can write a comment for CAFF files
- **Administrators**
  * Can delete CAFF files
  * Can edit (or remove) comments
  * Can perform the same actions as normal users
  
The user types and the use cases can be presented in a use case diagram:

![CAFF Webshop use cases](img/system_plan/usecases.png)

*Figure 1: CAFF Webshop use cases*

### Target of evaluation
Based on the functional requirements an initial system design can be constructed. The service is represented as `CAFF Webshop` which serves the different users.The login information for the users are stored in the `User Database`. The comments and CAFF files are stored in the `Content Database`. Since the intentions of the users can't be trusted the trust boundary is marked with red dashed lines in the figure.

![Initial system design](img/system_plan/dataflow.png)

*Figure 2: Initial system design*

### Security requirements and objectives
The secuirity requirements are classified under six categories:

1. Confidentiality
   - The passwords of the users must not be exposed for third parties.
1. Integrity 
    - Only the administrator users can delete or modify content on the service.
    - Only registered users can share content through the service.
1. Availability
    - *There are no availability requirements.*
1. Authentication
   - The users must use their own password to log in.
   - The unauthenticated users must log in with valid credentials to be recognized as users.
   - The administrator users are configured directly in the database.
1. Authorization
   - The users must be authenticated to perform the following tasks: browse, upload, preview and download CAFF files, create comments.
   - Only the administrator users can delete the uploaded CAFF files and modify or delete the comments.
1. Auditing
   - *There are no auditing requirements.*

The security objectives can be summarized as the following:
- Secure user data storage (user passwords)
- User authentication
- Role-based authorization (normal users, administrators)

### Threat assessment
Based on the security requirements and objectives, the initial system design can be refined to resolve all requirements.

![Refined system design](img/system_plan/dataflow_extended.png)

*Figure 3: Refined system design*

### Risk assessment and countermeasures
#### Risk assessment
- Spoofing
  - An attacker tries to impersonate a registered user.
  - An attacker tries to impersonate the `CAFF Webshop` for the users.
  - An attacker tries to impersonate the `User authenticator` for the `User database` component.
  - An attacker tries to impersonate the `User database` for the `User authenticator` component.
- Tampering
  - An attacker tries to tamper with the session cookie.
  - An attacker tries to manipulate an authentication response.
  - An attacker tries to manipulate the data in the `Content Database`.
- Repudiation
    - *No risks identified*
- Information disclosure
  - An attacker leaks the password database.
- Denial of service
  - Every component is susceptible to DoS.
- Elevation of privilege
  - A user tries to gain administrator privileges.

#### Countermeasures
- A password based authentication method is implemented.
- The passwords are stored as salted cryptographic hashes in the user database.
- A role-based access control system is implemented to manage the access for the different user types.
- The maximum size must be specified for the CAFF files, and further size restrictions (header length, etc.) must be applied for the parsed files to prevent some denial of service scenarios.
- The databases are hosted on the same machine as the `CAFF Webshop` and only local connections are accepted. An authenticated connection is established between these components.
- A secure HTTP connection (TLS) is used between the users and the `CAFF Webshop`, and the session cookies are cryptographically signed.

## System design

### Components and public interfaces

The system is made up of a two components, each providing a set of public APIs for user agents to consume:

- **User manager**: This component is responsible for handling operations related to the users themselves: registration of new users and user login.
    - Registration interface
![seq\_register.png](img/system_plan/seq_register.png)

    - Login interface
![seq\_login.png](img/system_plan/seq_login.png)

- **Content manager**: This component is responsible for handling operations related to all user content: CAFFs and associated comments.
    - The **content lookup** interface
![seq\_search.png](img/system_plan/seq_search.png)

    - The **comment listing** interface
![seq\_list\_comments.png](img/system_plan/seq_list_comments.png)

    - The **add comment** interface
![seq\_comment.png](img/system_plan/seq_comment.png)

    - The **download content** interface
![seq\_download.png](img/system_plan/seq_download.png)

    - The **comment editing** interface
![seq\_edit\_comment.png](img/system_plan/seq_edit_comment.png)

    - The **comment removal** interface
![seq\_remove\_comment.png](img/system_plan/seq_remove_comment.png)

    - The **preview content** interface
![seq\_preview.png](img/system_plan/seq_preview.png)

    - The **remove content** interface
![seq\_remove.png](img/system_plan/seq_remove.png)

    - The **upload content** interface
![seq\_upload.png](img/system_plan/seq_upload.png)


Below is a complete overview of all components with UMLsec notation:
![Component diagram with UMLsec extensions](img/system_plan/component.png)

## Testing framework

### Security testing

We assume that attackers can potentially reach the system via the Internet, and they will use its endpoints to send malicious input. Therefore, we need to scan the APIs shown above for vulnerabilities, and, being written in a memory-unsafe language, we will pay more attention on the CAFF parser component.

To discover vulnerabilities in our web application (and the server, too) we will run
- Arachni (or a similar automatic vulnerability scanner)
- sqlmap (to find DB management issues)

To discover low-level problems in the CAFF parser, we will also use
- AFL (American Fuzzy Loop, to test it on several inputs)
- valgrind

### Traditional testing

We also plan to create unit tests for our would-be classes to reveal further errors.
- For the CAFF parser, we will take advantage of the Google Test tool
- As we plan to write the server in Go, we will use its built-in testing package.