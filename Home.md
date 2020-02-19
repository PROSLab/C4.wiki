<img src="images/RELAZIONEBPDCC0.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>Università degli studi di Camerino</strong>
</p>
<p>
Documentazione progetto Business Process Digitalization and Cloud Computing
</p>
<p>
<strong>Your online repository for .bpmn models</strong>
</p>
<p>
<strong>Abstract</strong>
</p>
<p>
The project consists of a web platform which allows users to register and access the different .bpmn files uploaded to the platform repositories. Briefly, each registered user has a private repository accessible only to that user, while he can have access to all public repositories also of other users. Within a repository the user can create a .bpmn model, create folders, delete model or move folders.
</p>
<p>
The user can use both collaboration and choreography model within his repositories.
</p>
<p>
For every model the user can create different versions, then work on the desired version in order to have a history of the changes made to the same .bpmn model. User can open the desired version of the .bpmn file in the bpmn.io editor built-in inside the platform, or download directly this version, or a collection of versions for the same model, to his local machine. The user can check the validity and soundness of the model and see the results shown (available only for collaboration model) (actually not available in online view).
</p>
<p>
The registered user will have at his disposal a search-bar to search for a bpmn model in a repository and will be able to share his own models with other users.
</p>
<p>
User can use<strong> </strong>“C4 TOOL – COLLABORATION VS CHOREOGRAPHY CONFORMANCE CHECKING IN BPMN 2”, <strong> </strong>the C4 formal framework aims at supporting modelers to automatically check whether a collaboration conforms to a prescribed choreography.
</p>
<p>
It’s also possible to join two differents collaboration models using “merge” option. The tool allows you to join two different models (like sender and receiver), connecting the right  matching message flow, if they are.
</p>
<h2>
<strong>Installation (on local machine)</strong></h2>


<p>
Before downloading the project you need to prepare your local machine: for client-side project part Node.js is needed; instead for the server-side part you need to install Eclipse IDE for Java EE Developers.
</p>
<p>
Since the frontend part of the project was made with Angular, to start it you will need Node.js; while the server part is built using Java Spring WebFlux with Maven and then you'll need Java EE IDE to run the server. Now you can clone or download our project in GitHub repository. 
</p>
<p>
 Inside the project you will find two main subfolders, one is called SPMClient and contains all the client-side files; instead the other folder SPMServer contains server-side files.
</p>
<h2>
<strong>Usage (on local machine)</strong></h2>


<p>
If you want to use this framework on your machine, you have to set some parameters.
</p>
<p>
For the client, you must go in “package.json” file and change the “start” command.
</p>
<p>
If you want to run it, you have to change the command in
</p>
<p>
 “ ng serve --port “yourPort” --host  “yourIpAddress”  (personalize settings) or 
</p>
<p>
“ng serve” (default settings, localhost:4200)
</p>
<p>


<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC1.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC1.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
For the server, in the “CorsConfig.java” file, you have to change the variable “ALLOWED-ORIGIN”.
</p>
<p>
Obviously you have to set the same client’s  ip address and port.
</p>
<p>


<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC2.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC2.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Now to run the project it is necessary to simultaneously execute the client part and the server part:
</p>
<ul>

<li><strong>Run SPMClient:</strong> first at level Project-folder\SPMClient you need to execute the command npm install and then npm start. Once npm start is finished, usually an Angular Live Development Server will listen on “ipAddress:port-number”.  If you try to use the platform now, it won't work because the server is offline.
</li>
</ul>
<ul>

<li><strong>Run SPMServer:</strong> Open Java EE IDE, then in the top menu click on File, then Import, then Existing Maven Project choosing as Root Directory the folder SPMServer and putting the check on the suggested pom.xml file. Click on finish and wait for the project to be completely imported. This can require several minutes and you will notice the process looking at the bar on the right bottom. Once the project is ready, go to Project Explorer and right click on the root folder SPMServer, then Run As -> Spring Boot App. When the server starts now you can return to your browser where the client part is opened.
</li>
</ul>
<h2>
<strong>Online usage </strong></h2>


<p>
To use the online platform you need to connect to the link <a href="http://proslab.unicam.it:4900/login">http://proslab.unicam.it:4900/</a>
</p>
<h2>
<strong>API Reference</strong></h2>


<p>
We made a REST server that exposes a set of APIs for managing users and files. The following list contains all the APIs that our server exposes to the client.
</p>
<p>

<hr>
</p>
<p>
<strong>api/user/login</strong>
</p>
<ul>

<li><strong>description</strong>: 
<p>

    used to login the user. This will check if the given email and associated password exist.
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>email (string)
 
<li>password (string)
</li> 
</ul>

<li><strong>response</strong>: 
<ul>
 
<li>Success: JSON with user information
 
<li>Errors: User not found / Invalid password
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC3.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC3.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/user/signin</strong>
</p>
<ul>

<li><strong>description</strong>: 
<p>

    used to register a new user. An error will be returned if the given email already exists, otherwise it will be created a new user inside our remote database.
</p>
<ul>

<li><strong>method</strong>: POST

<li><strong>params to send</strong> (as application/JSON): 
<ul>
 
<li>name (string)
 
<li>surname (string)
 
<li>email (string)
 
<li>password (string)
</li> 
</ul>

<li><strong>response</strong>: 
<ul>
 
<li>Success: JSON with user registration information
 
<li>Errors: no JSON is returned (email already in use)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC4.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC4.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
api/user/pswRecovery
</p>
<ul>

<li><strong>description</strong>:
<p>

    used to start the recovery password process. A password recovery email with a specific link is sent to the email provided by the user if this email is already present in the database, then a registration exists. This link will contain the "uuid" and "pgid" params information that will be used then by the API /changePassword called in the next dedicated page. When a password recovery procedure starts, for that request a ChangePassword schema is created inside the remote database, and these information are stored here.
</p>
<ul>

<li><strong>method</strong>: POST

<li><strong>params to send </strong>(as application/JSON): 
<ul>
 
<li>email (string)
</li> 
</ul>

<li><strong>response</strong>: 
<ul>
 
<li>Success: "true" (if the email has been successfully sent)
 
<li>Errors: "Email not found" (if the email does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC5.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC5.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/user/changePassword</strong>
</p>
<ul>

<li><strong>description</strong>:
<p>

    used to update the password of an user with a new password. This is the second step of the password recovery API. "uuid" and "pgid" must be passed, and their values come from the result of pswRecovery API; the value of "password" is inserted by the user in the dedicated client page.
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send</strong>: 
<ul>
 
<li>uuid (string)
 
<li>pgid (string)
 
<li>password (string)
</li> 
</ul>

<li><strong>response</strong>: 
<ul>
 
<li>Success: JSON with updated user information
 
<li>Errors: "PasswordChange not found" (if uuid and pgid values are not correct)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC6.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC6.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/user/getUser</strong>
</p>
<ul>

<li><strong>description:</strong>
<p>

     used to retrieve an user simply passing an user id.
</p>
<ul>

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>id (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with user information
 
<li>Errors: JSON with "Internal server error" (if the given id does not exist)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC7.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC7.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/createRepository</strong>
</p>
<ul>

<li><strong>description:</strong>
<p>

    used to create a public or private repository for the given user. The params needed are "userId", "publicR" (true for creating a public repository; false instead for a private repository), "repositoryName" that is the name of the repository that will be shown to the users and "autore" that contains the real name of the repository creator. Notice that the file system that we implemented, stores all folders and file locally on our server, inside the dedicated folder "BPMFiles": using this API if the user does not have already a folder for him inside the "BPMFiles" folder, this folder, named with the user id, will be created, then the folder for the new repository will be created too, named with an unique id.
</p>
<p>

     Please see File System page on this Wiki for more information about our file system.
</p>
<ul>

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idUser (string)
 
<li>publicR (boolean)
 
<li>repositoryName (string)
 
<li>autore (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with repository path information
 
<li>Errors: JSON with "Internal server error" (if the given user id does not exist)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC8.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC8.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/createFolder</strong>
</p>
<ul>

<li><strong>description</strong>: 
<p>

    this API is used to create a folder inside a repository. The params needed are "idUser" that is the id of the current user, "idRepository" that is the id of the repository where the folder will be created, "folderName" that is the real name of the folder that will be shown to the user and "autore" that is the name of the user that is creating the folder.
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idUser (string)
 
<li>idRepository (string)
 
<li>folderName (string)
 
<li>autore (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with folder information
 
<li>Errors: JSON with "Internal server error" (if the given user id, or repository, id do not exist)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC9.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC9.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/createFile</strong>
</p>
<ul>

<li><strong>Description</strong>:
<p>

     this API is used to create a new file inside a repository or a folder. The params needed are "idUser" that is the id of the current user, "idRepository", "idFolder" (optional) that specifies the id of a folder where the user is creating the file (if that folder exist inside the repository), "originalName" that is the name of the file that will be shown to the users, "autore" that is the name of the user that is creating the file and "fileType" that assumes two value, "coreography" or "collaboration". This API will create a folder that is "hidden" to the user, but is used by the file system to wrap all the different versions of a single bpmn file. This API creates the file version n°1. The actual name of the file, ie the one not shown to the user but used in the file system, consists of the concatenation created by a dot between the id of this hidden wrapping folder and the file version.
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idUser (string)
 
<li>idRepository (string)
 
<li>idFolder (string)
 
<li>originalName (string)
 
<li>autore (string)
 
<li>fileType (string)
<ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with the information of the new file
 
<li>Errors: JSON with "Internal server error" (if the given user id, repository id or file type do not exist, or the given folder id is wrong)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert11" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC10.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert12">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC10.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/uploadFile</strong>
</p>
<ul>

<li><strong>Description</strong>: 
<p>

    This API is used to upload a file from the user's local machine. The file thus loaded can be placed directly at the repository level or inside a folder; a new schema containing all the information it is saved in the database and the current version is 1. The request type is MULTIPART_FORM_DATA so the params are "idUser", "idRepository", "autore", "fileType" and the uploaded file "files" itself.
</p>
<ul>

<li><strong>method</strong>: POST

<li><strong>params to send:</strong> 
<ul>
 
<li>idUser (string)
 
<li>idRepository (string)
 
<li>autore (string)
 
<li>fileType (string)
 
<li>files (file)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: the file is updated
 
<li>Errors: JSON with "Internal Server Error" message
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>api/file/modifyBodyFile</strong>
</p>
<ul>

<li><strong>Description:</strong>
<p>

     This API is used to upload a specific version of a file from the user's local machine. The file version thus loaded need to be placed directly inside the hidden wrapping folder for that file, and is going to replace that file with the specified version; this folder can be at repository level or inside a folder. The request type is MULTIPART_FORM_DATA so the params are "idUser", "idRepository", "idFolder" (optional), "version" and the uploaded file "files" itself.
</p>
<ul>

<li><strong>method</strong>: POST

<li><strong>params to send:</strong> 
<ul>
 
<li>idUser (string)
 
<li>idRepository (string)
 
<li>idFolder (string)
 
<li>version (string)
 
<li>files (file)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: "OK"
 
<li>Errors: JSON with "Internal Server Error" message
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>api/file/downloadFile</strong>
</p>
<ul>

<li><strong>Description:</strong>
<p>

     this API allows the user to download a specific file on his local machine. The params needed are "idFile" that is the id of the file that the user wants to download and the "version".
</p>
<ul>

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idFile (string)
 
<li>version (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: the download for the indicated file starts
 
<li>Errors: the download for the indicated file doesn't start (if the given file id does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert12" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC11.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert13">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC11.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/getAllRepo</strong>
</p>
<ul>

<li><strong>Description:</strong>
<p>

    this API returns a list of repository for a specific user. The param needed is "idUser".
</p>
<ul>

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idUser (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with all the repositories information
 
<li>Errors: empty JSON (if the given id does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert13" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC12.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert14">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC12.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/getRepoSpec</strong>
</p>
<ul>

<li><strong>Description:</strong>
<p>

     this API returns information about a specific repository. The param needed is "id" of the desired repository.
</p>
<ul>

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>id (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with the repository information
 
<li>Errors: empty JSON (if the given id does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert14" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC13.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert15">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC13.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/getAllFile</strong>
</p>
<ul>

<li><strong>Description</strong>: this API returns a JSON with a list of file inside a repository or a folder. The params needed are "idRepository" and "idFolder" (optional).

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idRepository (string)
 
<li>idFolder (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with information for all file inside a repository or a folder
 
<li>Errors: empty JSON (if the given ids don't exist in the database)
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert15" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC14.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert16">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC14.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/getAllFolders</strong>
</p>
<ul>

<li><strong>Description:</strong>
<p>

    <strong> </strong>this API returns a JSON with a list of folders inside a repository. The param needed is "idRepository".
</p>
<ul>

<li><strong>method: </strong>GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idRepository (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with information for all the folders inside the repository
 
<li>Errors: empty JSON (if the given id does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert16" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC15.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert17">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC15.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/getFolderSpec</strong>
</p>
<ul>

<li><strong>Description:</strong>
<p>

     this API returns a JSON with information about a specific folder, indicated by the param "id" for the folder.
</p>
<ul>

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>id (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with information for the specific folder
 
<li>Errors: empty JSON (if the given id does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert17" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC16.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert18">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC16.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/createNewVersion</strong>
</p>
<ul>

<li><strong>Description</strong>:
<p>

    this API is used for the creation of a new version for an existing file. The params needed are "idFile" and the "version". The needed "version" is the current version of the file that the user wants to upgrade: server will create a new version for the indicated file, copying the file with the version indicated and renaming it at the end with the new highest version available for that file. For example, if the user, taken a file that has 5 versions wants to create a new version starting from its version 1, will indicate "version" = 1 and the server will create a copy in the file system for that version 1 file renamed at the end with the value 6 (which indicates that version number 6 was created). That new file will be placed inside the hidden wrapping folder containing all the file versions.
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idFile (string)
 
<li>version (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with information for the new version of the file
 
<li>Errors: empty JSON (if the given file id does not exist in the database) / "Version does not exist" (if the given version that the user wants to copy does not exist)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert18" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC17.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert19">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC17.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/modifyRepoName</strong>
</p>
<ul>

<li><strong>Description</strong>:
<p>

     this API is used to change the name of a specific repository, ie the one that is shown to the user and not the one in the file system. The required params are "idRepository" and "newRepoName".
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idRepository (string)
 
<li>newRepoName (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with updated information for the repository
 
<li>Errors: "Repository not found" (if the given idRepository does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert19" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC18.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert20">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC18.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/modifyFileName</strong>
</p>
<ul>

<li><strong>Description</strong>:
<p>

     this API is used to change the name of a specific file, ie the one that is shown to the user and not the one in the file system. The required params are "idFile" and "newFileName".
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idFile (string)
 
<li>newFileName (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with updated information for the file
 
<li>Errors: "File not found" (if the given idFile does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert20" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC19.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert21">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC19.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/modifyRepoVisibility</strong>
</p>
<ul>

<li><strong>Description:</strong>
<p>

    this API is used to change the visibility for a repository. The params needed are "idRepository" and "newRepoVisibility" that can assume value true (to set the repository to public) or false (to set the repository to private).
</p>
<ul>

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idRepository (string)
 
<li>newRepoVisibility (boolean)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with updated information for the repository
 
<li>Errors: "Repository not found" (if the given idRepository does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert21" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC20.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert22">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC20.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/modifyFolderName</strong>
</p>
<ul>

<li><strong>Description</strong>: 
<p>

    this API is used to change the name for a folder, ie the one that is shown to the user and not the one in the file system. The required params are "idFolder" and "newFolderName".
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idFolder (string)
 
<li>newFolderName (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with updated information for the folder
 
<li>Errors: "Folder not found" (if the given idFolder does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert22" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC21.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert23">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC21.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/getFileSpec</strong>
</p>
<ul>

<li><strong>Description</strong>:
<p>

     this API is used to retrive information for a specific file. The required param is the file "id".
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>id (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with file information
 
<li>Errors: "File not found" (if the given idFile does not exist in the database)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert23" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC22.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert24">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC22.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/getAllRepoPublic</strong>
</p>
<ul>

<li><strong>Description</strong>: this API is used to retrive information for all the public repository in the database. No params are needed.

<li><strong>method</strong>: GET

<li><strong>params to send</strong>: none

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with all public repositories information
 
<li>Errors: none
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert24" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC23.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert25">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC23.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/deleteVersion</strong>
</p>
<ul>

<li><strong>Description:</strong>
<p>

     this API is used to delete a specific version for a file. Params needed are "idFile" and "version": the file with the indicated version and id is deleted from the file system, moreover on the file entity inside the db a deletedVersion array keeps track of every version number of the deleted file versions.
</p>
<ul>

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idFile (string)
 
<li>version (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: "true"
 
<li>Errors: none
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert25" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC24.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert26">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC24.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/exportCollection</strong>
</p>
<ul>

<li><strong>Description</strong>:
<p>

    this API is used to export the collection of all versions for a specific file in zip format. When the "idFile" is received, all the files on the corresponding hidden wrapping folder are zipped into an archive, named with the original file name (different from the one used by the file system).
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idFile (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: download of the zipped collection of file versions will start
 
<li>Errors: JSON with "internal error" message if the idFile does not exist inside the db
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert26" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC25.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert27">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC25.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/moveFile</strong>
</p>
<ul>

<li><strong>Description</strong>:
<p>

     this API is used to move a specific file from a specific location to another location of the same repository. The params needed "idUser", "idRepository", "idFolder" (optional) are related to the destination where the user want to move the file; instead "idFile" and "paths" are params that are related to the id of the file that the user is moving and the path where the moving file is located, respectively.
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idUser (string)
 
<li>idRepository (string)
 
<li>idFolder (string)
 
<li>idFile (string)
 
<li>paths (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: the file is correcly moved
 
<li>Errors: the wrong path, if almost one of the id passed is not correct
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert27" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC26.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert28">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC26.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/deleteFile</strong>
</p>
<ul>

<li><strong>Description</strong>: 
<p>

    this API is used to delete a file. Removing a file means remove entirely the hidden wrap folder and all the file inside this folder (the different versions of the file). Params needed are "idFile" that is the actual name of the hidden folder, "idRepository", "idUser" and "idFolder" that is optional (use only if the file is inside a folder).
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idRepository (string)
 
<li>idUser (string)
 
<li>idFolder (string)
 
<li>idFile (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: the file (so the hidden wrapping file versions folder) is correcly deleted
 
<li>Errors: JSON with "Internal Server Error" if one of the given ids does not exist
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert28" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC27.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert29">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC27.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/file/addValidity</strong>
</p>
<ul>

<li><strong>Description</strong>: 
<p>

    given an "idFile", this API is going to update information about "soundness", "safeness" and "validity" for that file.
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idFile (string)
 
<li>soundness (string)
 
<li>safeness (string)
 
<li>validity (boolean)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: JSON with updated file information
 
<li>Errors: JSON with "Internal Server Error" if the given id does not exist
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert29" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC28.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert30">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC28.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/share/repository</strong>
</p>
<ul>

<li><strong>Description</strong>: 
<p>

    this API is used to share a repository. The visibility of the specified repository will be set to public, while an email is sent to the email of the user which we want to share the repository to, and contains the link that points to this shared repository. Params needed are the "idRepository" and the "emailTo".
</p>
<ul>

<li><strong>method</strong>: GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idRepository (string)
 
<li>emailTo (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: "true" (the email is sent to the user)
 
<li>Errors: "Repository not found" (if the idRepository does not exist in the database) / JSON "Internal Server Error" (if the email could not be sent)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert30" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC29.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert31">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC29.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>api/share/file</strong>
</p>
<ul>

<li><strong>Description:</strong>
<p>

     this API is used to share a file. For doing that, a new public repository is created, the file (so the hidden folder with all the versions of that file) is copied into that new repository, while an email is sent to the email of the user which we want to share the file to, and contains the link that points to this shared repository with the copy of the specified file. The params needed are "idFile" (file to share), "emailTo", "repositoryName" (the name of the new repository that will be created), "idUser" (id of the user folder where we want to create the new repository) and "autore" (of the new repository).
</p>
<ul>

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>idFile (string)
 
<li>emailTo (string)
 
<li>idUser(string)
 
<li>repositoryName (string)
 
<li>autore (string)
</li> 
</ul>

<li><strong>response:</strong> 
<ul>
 
<li>Success: "true" (the email is sent to the user)
 
<li>Errors: "File not found" (if the idFile does not exist in the database) / JSON "Internal Server Error" (if the email could not be sent)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
<strong>Usage example:</strong>
</p>
<p>


<p id="gdcalert31" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC30.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert32">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC30.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
<strong>/api/modelcheck/upload</strong>
</p>
<ul>

<li><strong>Description:</strong>
<p>

    Run a DFS algorithm on the models to generate the related LTS contained in the .aut files.
</p>
<ul>

<li><strong>method:</strong> POST

<li><strong>params to send:</strong> 
<ul>
 
<li>collaboration (File)
 
<li>choreography (File)
</li> 
</ul>

<li><strong>response:</strong>
<p>

    The result is a JSON File if the response is success. In the Json file there are two fields: 
</p> 
<ul>
 
<li>choreography (that contain the choreography’s name of the .aut file)
 
<li>collaboration (that contain the collaboration’s name of the .aut file)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
<p>
Return 500 Internal Error, if an error occurs.
</p>
<p>
<strong>/api/modelcheck/download</strong>
</p>
<ul>

<li><strong>Description:</strong>
</li>
</ul>
<p>
Download the .aut file whose name is specified as a parameter in the "filename" and a boolean to specify if is a collaboration or a choreography model..
</p>
<ul>

<li><strong>method:</strong> GET

<li><strong>params to send:</strong> 
<ul>
 
<li>filename ( contain the String of name of the .aut file)
 
<li>collaboration ( is a boolean, true if is a collaboration file, false if is a choreography file)
</li> 
</ul>

<li><strong>response:</strong>
<p>

    Download the file in your system
</p>
</li>
</ul>
<p>
<strong>/api/modelcheck/check_equivalence</strong>
</p>
<ul>

<li><strong>Description:</strong>
</li>
</ul>
<p>
Use the "ltscompare" executable of the MCRL2 tool to perform the equivalences Trace, Branching and Bisimulation between models, with or without Weak.
</p>
<ul>

<li><strong>method:</strong> POST

<li><strong>params to send:</strong> 
<ul>
 
<li>weak (boolean, true o false)
 
<li>equivalence ( contain “Trace”, “Branching” or “Bisimulation” value)
 
<li>collaborationPath (name of .aut collaboration file)
 
<li>choreographyPath (name of .aut choreography file)
</li> 
</ul>

<li><strong>response:</strong>
<p>

    Return a Json object that contain the following fields: “state”,”resultState”,”command”,”log”,”result”,”counterExample”
</p>
</li>
</ul>
<p>
<strong>/api/modelcheck/mergemodel </strong>
</p>
<ul>

<li><strong>Description:</strong>
</li>
</ul>
<p>
It takes 2 collaboration files as input generates a file that corresponds to the merge of the two files, if they meet certain requirements.
</p>
<p>
Connect a task sender of one file with the task receiver of the other file via message flow only if the message flows have the same label on both files.
</p>
<ul>

<li><strong>method:</strong> POST

<li><strong>params to send:</strong> 
<ul>
 
<li>sender (sender collaboration file)
 
<li>receiver (receiver collaboration file)
</li> 
</ul>

<li><strong>response:</strong>
<p>

    - File containing both models linked via messageFlow
</p>
<p>

    - If the models have a different number of message flows -> returns BadRequest 400 with a message
</p>
<p>

    - A name of a message flow of the first model is not present in the second model -> returns BadRequest 400 with a message
</p>
<p>

    - A name of a message flow of the second model is not present in the first model -> returns BadRequest 400 with a message
</p>
<p>

    - The name is present but the message flow sender of one model does not have the respective receiver in the other model (and vice versa) -> returns BadRequest 400 with a message
</p>
</li>
</ul>
<h2>
<strong>File system with MongoDB</strong></h2>


<h3><strong>Overview</strong></h3>


<p>
We can distinguish two families of data in our application:
</p>
<ul>

<li>Data saved on database, such as file information, user information, repository information, folder information, temporary information for password changes

<li>Physical .bpmn files and folders managed by our local file system
</li>
</ul>
<p>
The first information are stored and managed by MongoDB, a document-oriented NoSQL DBMS; while the latter are the physical .bpmn files and the folders that organize them and are managed by our file system and saved locally on our server. For example, if the user creates a new .bpmn template, this physical file is saved to the local file system on our server, while information such as file id, file name, author, creation date and version are stored inside a JSON document present remotely on MongoDB. The following image will show this concept:
</p>
<p>


<p id="gdcalert32" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC31.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert33">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC31.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
In the left image “a”, we physically see the file saved on the server disk locally, while in the right image "b" all the information for this file: the structure of this JSON document is well dictated by the entity classes, called domain classes or POCO classes, which contain simply all the properties for what is called "Entity" and for every property a get method and a set method. 
</p>
<p>
We have identified five entities: File, Folder, Repository, User and PasswordChange.
</p>
<h3><strong>MongoDB</strong></h3>


<p>
We have created a document-oriented NoSQL database in mongoDB called "C4":
</p>
<p>
To connect to this database we have to set a connection string from our server.
</p>
<p>
For each entity created by us, we find a collection of JSON documents:
</p>
<p>


<p id="gdcalert33" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC32.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert34">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC32.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Each collection list all the JSON documents, and each document contains information about a particular user, file, repository, folder or active password changing process.
</p>
<p>
 For example we see Users documents:
</p>
<p>


<p id="gdcalert34" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC33.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert35">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC33.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
For each User document, or let's say user stored in our database, we find properties like "id", "name", "surname", "email" and "password" that are, the properties defined in the POCO class User.java.
</p>
<p>
 <a href="https://github.com/PROSLab-Team/C4/blob/master/SPMServer/src/main/java/com/spm/api/entity/User.java">Click here to see the User.java file.</a>
</p>
<p>
 The other entities properties are defined by the following classes:
</p>
<ul>

<li>File: <a href="https://github.com/PROSLab-Team/C4/blob/master/SPMServer/src/main/java/com/spm/api/entity/FileEntity.java">FileEntity.java</a>

<li>Folder: <a href="https://github.com/PROSLab-Team/C4/blob/master/SPMServer/src/main/java/com/spm/api/entity/Folder.java">Folder.java</a>

<li>Password change: <a href="https://github.com/PROSLab-Team/C4/blob/master/SPMServer/src/main/java/com/spm/api/entity/PasswordChange.java">PasswordChange.java</a>

<li>Repository: <a href="https://github.com/PROSLab-Team/C4/blob/master/SPMServer/src/main/java/com/spm/api/entity/Repository.java">Repository.java</a>
</li>
</ul>
<h3><strong>File System</strong></h3>


<p>
Files and folders are saved locally on the server and they are all contained within a folder called BPMFiles which is at the root level of the server. In the structure we thought, a file corresponds to a specific version of a .bpmn model, while the repositories and the folders correspond to the system folders. We can see the following abstraction:
</p>
<p>


<p id="gdcalert35" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC34.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert36">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC34.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
For each registered user is created a dedicated system folder renamed with the id of that specific user. Within this "user" system folder we immediately find the repositories of that user, and each repository is a system folder renamed with the id of that repository. Within a "repository" system folder we can find a system folder "folder" renamed with the id of that folder, or a system "file" folder renamed the file id containing a .bpmn file for each version of that file. Each .bpmn file is renamed with the file id + version number. The "file" folder is an hidden system folder unknown to the user and is used by our file system as a container for all versions of a specific file. In turn, a "folder" system folder can contain several "file" system folders. This is an example of a possible scenario within our file system:
</p>
<p>


<p id="gdcalert36" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC35.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert37">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC35.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
The path to access the first version of the only file for the first user is the following:
</p>
<p>
<em>Root/idUser/idRepository/idFile/idFile.version</em>
</p>
<p>
<strong><em>Example:</em></strong>
</p>
<p>
<strong>BPMFiles/5c6aee05250d3e3990f54044/5c6c4ddd270d3e4cac53cf05/5c6c4ddd270d3e4cac53cf06/5c6c4ddd270d3e4cac53cf06.1 </strong>
</p>
<p>
The path to access the third version of a file for the second user conteined inside a folder is the following:
</p>
<p>
<em>Root/idUser/idRepository/idFolder/idFile/idFile.version</em>
</p>
<p>
<strong><em>Example:</em></strong>
</p>
<p>
<strong>BPMFiles/5c6aee05270d3e3990f54044/5c6c21f2270d3e2960cf8cae/5c6b10b8270d3e3990f54048/5c6b10b8270d3e3990f54048.3 </strong>
</p>
<p>
These ids are only used by our file system and are stored inside MongoDB, in fact, the ids will never be shown to the user, while rather, the user will display the real names of other users, repositories, folders and files while using our application, also stored in the remote database.
</p>
<h2>
<strong>Server Architecture</strong></h2>


<p>


<p id="gdcalert37" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC36.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert38">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC36.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Other than dependency management, Maven helps in cleaning and building the project. It is incorporated in Eclipse and can be used as well via command prompt.
</p>
<p>
To obtain a non-blocking web stack to handle concurrency with a small number of threads and scale with fewer hardware resources, we used Java Spring WebFlux, in particular we used a Functional Endpoints programming model: Lambda-based and functional programming model, with set of utilities that the application can use to route and handle requests.
</p>
<h3>
<strong>Server architecture</strong></h3>


<p>


<p id="gdcalert38" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC37.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert39">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC37.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Meaning of the main folders:
</p>
<ul>

<li><strong>com.spm.api:</strong> contains the main file for running the server.

<li><strong>com.spm.api.config:</strong> contains server configuration files like cors, email and security configurations.

<li><strong>com.spm.api.entity:</strong> contains simple Java classes representing the abstraction of each entity of MongoDb database that we used.

<li><strong>com.spm.api.routes:</strong> contains the files that specify router functions used to route the requests to the corresponding handler function.

<li><strong>com.spm.api.handlers</strong>: an handler is a function that accesses the HTTP method, URI, headers, query parameters or body of a single request. Then it uses a declarative composition of asynchronous logic to compose server response. In this asynchronous logic, a handler could use an abstraction level called service, to make database-side calls and perform business logic with retrieved data.

<li><strong>com.spm.api.services:</strong> services are functions that use methods for database calls and perform business logic.

<li><strong>com.spm.api.repository: </strong>a repository is an interface for principal database calls methods.
</li>
</ul>
<h2>
<strong>User guide</strong></h2>


<p>
In this guide we will see how to use our platform.
</p>
<p>
The first page shown to the user is the following:
</p>
<p>


<p id="gdcalert39" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC38.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert40">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC38.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Here the unregistered user can log in, register, retrieve his password or view the public repositories of all other registered users. By clicking on "Public Repositories" you can view the list of all public repositories even if this user is not logged in:
</p>
<p>


<p id="gdcalert40" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC39.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert41">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC39.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Once the user selects the repository he wants to use, the following page shows the list of folders and .bpmn files present at the repository level. The user will open these resources in read-only mode, in fact it will not be able to modify, upload files or folders; there is also a search bar to perform a search based on parameters such as "Name", "Creation date" and "Author": by setting the search values, the underlying list of contents is filtered.
</p>
<p>


<p id="gdcalert41" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC40.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert42">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC40.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Clicking on the affected file will open a preview page of the file. If the user is not logged in he can only select the version of the model he is interested in, without being able to upload other versions.
</p>
<p>


<p id="gdcalert42" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC41.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert43">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC41.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Once the desired version is selected, the model opens in the editor. The user can only export the model or make temporary changes: even here the changes that the user not logged in will bring to this file, can not be saved.
</p>
<p>


<p id="gdcalert43" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC42.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert44">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC42.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Let's create a user now. To do so, click on the SignUp item in the upper left menu. Now the user must enter the registration information.
</p>
<p>


<p id="gdcalert44" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC43.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert45">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC43.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Once registered, the user can log in to the login page using email and password. Once logged in, the user will see his dashboard:
</p>
<p>


<p id="gdcalert45" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC44.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert46">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC44.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
In the lower part of the dashboard there is a list of all the repositories, both public and private, of the logged in user. At this point, the user can create a new repository: clicking on the "+ Create New Repository" button will open a popup that will allow you to enter a name for the repository you are creating and visibility, which can be public or private.
</p>
<p>


<p id="gdcalert46" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC45.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert47">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC45.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
The newly created private repository will only appear in the creator's dashboard and will not be shown in the public repositories list. Returning to the list of public repositories, this time the registered user can open files and folders of all public repositories also in writing mode, then can make changes to files, upload, move files etc. We see these same operations by observing them within the newly created private repository. Clicking on the repository name will open a drop-down menu where the user can make changes to the repository, create a folder, create a new file, import a new file or share the same repository with another.
</p>
<p>


<p id="gdcalert47" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC46.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert48">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC46.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
If the user clicks the "Modify Repository" option, he will be able to change the name of the repository by a popup. Let's insert the new name:
</p>
<p>


<p id="gdcalert48" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC47.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert49">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC47.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
With the "Create folder" option, the user is given the possibility to create a folder to organize his models better. Once the folder is created, this is displayed in the list of resources contained in the repository.
</p>
<p>


<p id="gdcalert49" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC48.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert50">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC48.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Another option to take into consideration is that of "Sharing repository": the user can select an email to send a link to another user, if he wants to share the repository. Note that a private repository, once shared with another user, will become public, so it will also appear in the list of public repositories.
</p>
<p>


<p id="gdcalert50" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC49.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert51">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC49.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
With the "Import file" option, the user can upload a file on his local machine. At this point, this .bpmn file will be shown in the resource list. Note that for this file, its version 1 will be generated immediately.
</p>
<p>


<p id="gdcalert51" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC50.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert52">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC50.png" width="" alt="alt_text" title="image_tooltip">
Now let's create a new file. A window will open that will allow the user to create a file of type collaboration or choreography:
</p>
<p>


<p id="gdcalert52" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC51.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert53">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC51.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Once the file is created, the user will be redirected to the editor and can create the relative model. Once you have created the model you can save it as it is a registered user.
</p>
<p>


<p id="gdcalert53" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC52.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert54">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC52.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
When the user saves the newly created file (hence version number 1) now, he will be asked to enter a name:
</p>
<p>


<p id="gdcalert54" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC53.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert55">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC53.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Now that the file has been created it is possible to reopen it from the list of resources contained in the repository. At this point, however, is shown a page that will allow the user to create a new version for that same file, choose the version of that file to open, to delete or download locally.
</p>
<p>
By clicking on the "Create new version" button, a new version of the file is created. The new version is created starting from the current selected version, then a copy of the desired version is made and the first available next version number is assigned. The list of versions of the same file is shown in the drop-down menu on the left:
</p>
<p>
ù

<p id="gdcalert55" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC54.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert56">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC54.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Within the page where you can select the version for a specific file, you can also perform a series of operations:
</p>
<p>


<p id="gdcalert56" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC55.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert57">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC55.png" width="" alt="alt_text" title="image_tooltip">

</p>
<ul>

<li>Modify File Name: allows the user to change the file name.

<li>Move File: allows the user to move a file within a folder of the same repository.

<li>Share file: allows you to share the file with another user. If the repository where the file is located is private, a new public repository is created containing the copy of this file and shared with another user by means of a link sent by email.

<li>Download ZIP models: allows the user to download locally a zip file containing all the versions of this file.

<li>Delete File: allows the user to delete the file, so all versions for that file.
</li>
</ul>
<p>


<p id="gdcalert57" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC56.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert58">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC56.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
In this page you can also decide to merge the model with another collaboration model already present in your system.
</p>
<p>
If there is the right matching of the message flows in the two models, the merge will be correct and you will show the result in a new page.
</p>
<p>


<p id="gdcalert58" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC57.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert59">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC57.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
This is the c4 initial page for matching two models. In this page you can choose two models from your system, one collaboration and one choreography and then apply the matching.
</p>
<p>


<p id="gdcalert59" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC58.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert60">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC58.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
This is the result of the two file matched. The results are the two .aut files. You can download the files or see the diagram.
</p>
<p>


<p id="gdcalert60" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC59.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert61">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC59.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>


<p id="gdcalert61" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC60.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert62">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC60.png" width="" alt="alt_text" title="image_tooltip">

</p>
<p>
Then you can check the  equivalence of the two models that show the result and a counterExample.
</p>
<p>


<p id="gdcalert62" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/RELAZIONEBPDCC61.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert63">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/RELAZIONEBPDCC61.png" width="" alt="alt_text" title="image_tooltip">

</p>