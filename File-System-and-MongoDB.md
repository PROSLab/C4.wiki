<h3><strong>Overview</strong></h3>
<p>We can distinguish two families of data in our application:</p>
<ul>
<li>Data saved on database, such as file information, user information, repository information, folder information, temporary information for password changes</li>
<li>Physical .bpmn files and folders managed by our local file system</li>
</ul>
<p>The first information are stored and managed by MongoDB, a document-oriented NoSQL DBMS; while the latter are the physical .bpmn files and the folders that organize them and are managed by our file system and saved locally on our server. For example, if the user creates a new .bpmn template, this physical file is saved to the local file system on our server, while information such as file id, file name, author, creation date and version are stored inside a JSON document present remotely on MongoDB. The following image will show this concept:</p>
<p>In the left image &ldquo;a&rdquo;, we physically see the file saved on the server disk locally, while in the right image "b" all the information for this file: the structure of this JSON document is well dictated by the entity classes, called domain classes or POCO classes, which contain simply all the properties for what is called "Entity" and for every property a get method and a set method.</p>
<p>We have identified five entities: File, Folder, Repository, User and PasswordChange.</p>
<h3><strong>MongoDB</strong></h3>
<p>We have created a document-oriented NoSQL database in mongoDB called "C4":</p>
<p>To connect to this database we have to set a connection string from our server.</p>
<p>For each entity created by us, we find a collection of JSON documents:</p>
<p>Each collection list all the JSON documents, and each document contains information about a particular user, file, repository, folder or active password changing process.</p>
<p>&nbsp;For example we see Users documents:</p>
<p>For each User document, or let's say user stored in our database, we find properties like "id", "name", "surname", "email" and "password" that are, the properties defined in the POCO class User.java.</p>
<p>&nbsp;<a href="https://github.com/PROSLab-Team/C4/blob/master/SPMServer/src/main/java/com/spm/api/entity/User.java">Click here to see the User.java file.</a></p>
<p>&nbsp;The other entities properties are defined by the following classes:</p>
<ul>
<li>File: <a href="https://github.com/PROSLab-Team/C4/blob/master/SPMServer/src/main/java/com/spm/api/entity/FileEntity.java">java</a></li>
<li>Folder: <a href="https://github.com/PROSLab-Team/C4/blob/master/SPMServer/src/main/java/com/spm/api/entity/Folder.java">java</a></li>
<li>Password change: <a href="https://github.com/PROSLab-Team/C4/blob/master/SPMServer/src/main/java/com/spm/api/entity/PasswordChange.java">java</a></li>
<li>Repository: <a href="https://github.com/PROSLab-Team/C4/blob/master/SPMServer/src/main/java/com/spm/api/entity/Repository.java">java</a></li>
</ul>
<h3><strong>File System</strong></h3>
<p>Files and folders are saved locally on the server and they are all contained within a folder called BPMFiles which is at the root level of the server. In the structure we thought, a file corresponds to a specific version of a .bpmn model, while the repositories and the folders correspond to the system folders. We can see the following abstraction:</p>
<p>For each registered user is created a dedicated system folder renamed with the id of that specific user. Within this "user" system folder we immediately find the repositories of that user, and each repository is a system folder renamed with the id of that repository. Within a "repository" system folder we can find a system folder "folder" renamed with the id of that folder, or a system "file" folder renamed the file id containing a .bpmn file for each version of that file. Each .bpmn file is renamed with the file id + version number. The "file" folder is an hidden system folder unknown to the user and is used by our file system as a container for all versions of a specific file. In turn, a "folder" system folder can contain several "file" system folders. This is an example of a possible scenario within our file system:</p>
<p>&nbsp;</p>
<p>The path to access the first version of the only file for the first user is the following:</p>
<p><em>Root/idUser/idRepository/idFile/idFile.version</em></p>
<p><strong><em>Example:</em></strong></p>
<p><strong>BPMFiles/5c6aee05250d3e3990f54044/5c6c4ddd270d3e4cac53cf05/5c6c4ddd270d3e4cac53cf06/5c6c4ddd270d3e4cac53cf06.1 </strong></p>
<p>The path to access the third version of a file for the second user conteined inside a folder is the following:</p>
<p><em>Root/idUser/idRepository/idFolder/idFile/idFile.version</em></p>
<p><strong><em>Example:</em></strong></p>
<p><strong>BPMFiles/5c6aee05270d3e3990f54044/5c6c21f2270d3e2960cf8cae/5c6b10b8270d3e3990f54048/5c6b10b8270d3e3990f54048.3 </strong></p>
<p>These ids are only used by our file system and are stored inside MongoDB, in fact, the ids will never be shown to the user, while rather, the user will display the real names of other users, repositories, folders and files while using our application, also stored in the remote database.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h2><strong>Server Architecture</strong></h2>
<p>Other than dependency management, Maven helps in cleaning and building the project. It is incorporated in Eclipse and can be used as well via command prompt.</p>
<p>&nbsp;</p>
<p>To obtain a non-blocking web stack to handle concurrency with a small number of threads and scale with fewer hardware resources, we used Java Spring WebFlux, in particular we used a Functional Endpoints programming model: Lambda-based and functional programming model, with set of utilities that the application can use to route and handle requests.</p>
<p>&nbsp;</p>
<h3><strong>Server architecture</strong></h3>
<p>Meaning of the main folders:</p>
<ul>
<li><strong>spm.api:</strong> contains the main file for running the server.</li>
<li><strong>spm.api.config:</strong> contains server configuration files like cors, email and security configurations.</li>
<li><strong>spm.api.entity:</strong> contains simple Java classes representing the abstraction of each entity of MongoDb database that we used.</li>
<li><strong>spm.api.routes:</strong> contains the files that specify router functions used to route the requests to the corresponding handler function.</li>
<li><strong>spm.api.handlers</strong>: an handler is a function that accesses the HTTP method, URI, headers, query parameters or body of a single request. Then it uses a declarative composition of asynchronous logic to compose server response. In this asynchronous logic, a handler could use an abstraction level called service, to make database-side calls and perform business logic with retrieved data.</li>
<li><strong>spm.api.services:</strong> services are functions that use methods for database calls and perform business logic.</li>
<li><strong>spm.api.repository: </strong>a repository is an interface for principal database calls methods.</li>
</ul>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h2><strong>User guide</strong></h2>
<p>In this guide we will see how to use our platform.</p>
<p>The first page shown to the user is the following:</p>
<p>Here the unregistered user can log in, register, retrieve his password or view the public repositories of all other registered users. By clicking on "Public Repositories" you can view the list of all public repositories even if this user is not logged in:</p>
<p>Once the user selects the repository he wants to use, the following page shows the list of folders and .bpmn files present at the repository level. The user will open these resources in read-only mode, in fact it will not be able to modify, upload files or folders; there is also a search bar to perform a search based on parameters such as "Name", "Creation date" and "Author": by setting the search values, the underlying list of contents is filtered.</p>
<p>Clicking on the affected file will open a preview page of the file. If the user is not logged in he can only select the version of the model he is interested in, without being able to upload other versions.</p>
<p>&nbsp;</p>
<p>Once the desired version is selected, the model opens in the editor. The user can only export the model or make temporary changes: even here the changes that the user not logged in will bring to this file, can not be saved.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>Let's create a user now. To do so, click on the SignUp item in the upper left menu. Now the user must enter the registration information.</p>
<p>&nbsp;</p>
<p>Once registered, the user can log in to the login page using email and password. Once logged in, the user will see his dashboard:</p>
<p>In the lower part of the dashboard there is a list of all the repositories, both public and private, of the logged in user. At this point, the user can create a new repository: clicking on the "+ Create New Repository" button will open a popup that will allow you to enter a name for the repository you are creating and visibility, which can be public or private.</p>
<p>&nbsp;</p>
<p>The newly created private repository will only appear in the creator's dashboard and will not be shown in the public repositories list. Returning to the list of public repositories, this time the registered user can open files and folders of all public repositories also in writing mode, then can make changes to files, upload, move files etc. We see these same operations by observing them within the newly created private repository. Clicking on the repository name will open a drop-down menu where the user can make changes to the repository, create a folder, create a new file, import a new file or share the same repository with another.</p>
<p>&nbsp;</p>
<p>If the user clicks the "Modify Repository" option, he will be able to change the name of the repository by a popup. Let's insert the new name:</p>
<p>With the "Create folder" option, the user is given the possibility to create a folder to organize his models better. Once the folder is created, this is displayed in the list of resources contained in the repository.</p>
<p>&nbsp;</p>
<p>Another option to take into consideration is that of "Sharing repository": the user can select an email to send a link to another user, if he wants to share the repository. Note that a private repository, once shared with another user, will become public, so it will also appear in the list of public repositories.</p>
<p>With the "Import file" option, the user can upload a file on his local machine. At this point, this .bpmn file will be shown in the resource list. Note that for this file, its version 1 will be generated immediately.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>Now let's create a new file. A window will open that will allow the user to create a file of type collaboration or choreography:</p>
<p>&nbsp;</p>
<p>Once the file is created, the user will be redirected to the editor and can create the relative model. Once you have created the model you can save it as it is a registered user.</p>
<p>When the user saves the newly created file (hence version number 1) now, he will be asked to enter a name:</p>
<p>Now that the file has been created it is possible to reopen it from the list of resources contained in the repository. At this point, however, is shown a page that will allow the user to create a new version for that same file, choose the version of that file to open, to delete or download locally.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>By clicking on the "Create new version" button, a new version of the file is created. The new version is created starting from the current selected version, then a copy of the desired version is made and the first available next version number is assigned. The list of versions of the same file is shown in the drop-down menu on the left:</p>
<p>&ugrave;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>Within the page where you can select the version for a specific file, you can also perform a series of operations:</p>
<p>&nbsp;</p>
<ul>
<li>Modify File Name: allows the user to change the file name.</li>
<li>Move File: allows the user to move a file within a folder of the same repository.</li>
<li>Share file: allows you to share the file with another user. If the repository where the file is located is private, a new public repository is created containing the copy of this file and shared with another user by means of a link sent by email.</li>
<li>Download ZIP models: allows the user to download locally a zip file containing all the versions of this file.</li>
<li>Delete File: allows the user to delete the file, so all versions for that file.</li>
</ul>
<p>&nbsp;</p>
<p>In this page you can also decide to merge the model with another collaboration model already present in your system.</p>
<p>If there is the right matching of the message flows in the two models, the merge will be correct and you will show the result in a new page.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>This is the c4 initial page for matching two models. In this page you can choose two models from your system, one collaboration and one choreography and then apply the matching.</p>
<p>This is the result of the two file matched. The results are the two .aut files. You can download the files or see the diagram.</p>
<p>Then you can check the&nbsp; equivalence of the two models that show the result and a counterExample.</p>
<p>&nbsp;</p>