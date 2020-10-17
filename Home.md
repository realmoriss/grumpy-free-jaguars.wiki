# CAFF Webshop
## Product description
The product is an open source online service which stores user generated content. The service is able to host the content for end users. The content are CAFF (CrySyS Animated File Format) files along with user written comments.

## Requirements
### Functional requirements
The customer has the following functional requirements for the product:
* Users should be able to register and log in.
* Users should upload, download and browse CAFF files.
* Users should comment on CAFF files.
* Special users with administrator priviliges should exist and only the administrators should delete and modify the stored content.
* The store should be able to parse CAFF files.
* The CAFF parser should be implemented in C/C++ language for performance reasons.
* A preview must be generated and presented for the CAFF files in the webshop.
* A web/mobile client application must be created for the end users.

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
*CAFF Webshop use cases*

### Target of evaluation
Based on the functional requirements an initial system design can be constructed. The service is represented as `CAFF Webshop` which serves the different users.The login information for the users are stored in the `User Database`. The comments and CAFF files are stored in the `Content Database`. Since the intentions of the users can't be trusted the trust boundary is marked with red dashed lines in the figure.

![Initial system design](img/system_plan/dataflow.png)
*Initial system design*

### Security requirements and objectives
The secuirity requirements are classified under six categories:

1. Confidentiality
   - The passwords of the users must not be exposed for third parties.
1. Integrity 
    - Only the administrator users can modify the content on the service.
    - Only registered users can share content through the service.
1. Availability
    - *There are no availability requirements.*
1. Authentication
   - The users must use their own password to log in.
   - The unauthenticated users must log in with valid credentials to be recognized as users.
   - The administrator users are configured directly in the database.
1. Authorization
   - The users must be authenticated to perform the following tasks: browse, upload, preview and download CAFF files, create comments.
   - Only the administrator users can modify the user uploaded content.
1. Auditing
   - *There are no auditing requirements.*

The security objectives can be summarized as the following:
- Secure user data storage (user passwords)
- User authentication
- Role-based authorization (normal users, administrators)

### Threat assessment
Based on the security requirements and objectives, the initial system design can be refined to resolve all requirements.

![Refined system design](img/system_plan/dataflow_extended.png)
*Refined system design*

### Risk assessment and countermeasures

## System design

## Testing framework