<p>We made a REST server that exposes a set of APIs for managing users and files. The following list contains all the APIs that our server exposes to the client.</p>
<p><strong>api/user/login</strong></p>
<ul>
<li><strong>description</strong>:</li>
</ul>
<p>used to login the user. This will check if the given email and associated password exist.</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>email (string)</li>
<li>password (string)</li>
</ul>
</li>
<li><strong>response</strong>:
<ul>
<li>Success: JSON with user information</li>
<li>Errors: User not found / Invalid password</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>

<a href="https://ibb.co/kMTswv7"><img src="https://i.ibb.co/mSKV2gj/image.png" alt="image" border="0"></a><br />

<p><strong>api/user/signin</strong></p>
<ul>
<li><strong>description</strong>:</li>
</ul>
<p>used to register a new user. An error will be returned if the given email already exists, otherwise it will be created a new user inside our remote database.</p>
<ul>
<li><strong>method</strong>: POST</li>
<li><strong>params to send</strong> (as application/JSON):
<ul>
<li>name (string)</li>
<li>surname (string)</li>
<li>email (string)</li>
<li>password (string)</li>
</ul>
</li>
<li><strong>response</strong>:
<ul>
<li>Success: JSON with user registration information</li>
<li>Errors: no JSON is returned (email already in use)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/2sJbKKk"><img src="https://i.ibb.co/Brk1ssC/image.png" alt="image" border="0"></a><br />

<p>api/user/pswRecovery</p>
<ul>
<li><strong>description</strong>:</li>
</ul>
<p>used to start the recovery password process. A password recovery email with a specific link is sent to the email provided by the user if this email is already present in the database, then a registration exists. This link will contain the "uuid" and "pgid" params information that will be used then by the API /changePassword called in the next dedicated page. When a password recovery procedure starts, for that request a ChangePassword schema is created inside the remote database, and these information are stored here.</p>
<ul>
<li><strong>method</strong>: POST</li>
<li><strong>params to send </strong>(as application/JSON):
<ul>
<li>email (string)</li>
</ul>
</li>
<li><strong>response</strong>:
<ul>
<li>Success: "true" (if the email has been successfully sent)</li>
<li>Errors: "Email not found" (if the email does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/VV6Qd8D"><img src="https://i.ibb.co/kKZ9pF0/image.png" alt="image" border="0"></a><br />

<p><strong>api/user/changePassword</strong></p>
<ul>
<li><strong>description</strong>:</li>
</ul>
<p>used to update the password of an user with a new password. This is the second step of the password recovery API. "uuid" and "pgid" must be passed, and their values come from the result of pswRecovery API; the value of "password" is inserted by the user in the dedicated client page.</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send</strong>:
<ul>
<li>uuid (string)</li>
<li>pgid (string)</li>
<li>password (string)</li>
</ul>
</li>
<li><strong>response</strong>:
<ul>
<li>Success: JSON with updated user information</li>
<li>Errors: "PasswordChange not found" (if uuid and pgid values are not correct)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/1RhvhY2"><img src="https://i.ibb.co/bNqWqjd/image.png" alt="image" border="0"></a><br />


<p><strong>api/user/getUser</strong></p>
<ul>
<li><strong>description:</strong></li>
</ul>
<p>&nbsp;used to retrieve an user simply passing an user id.</p>
<ul>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>id (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with user information</li>
<li>Errors: JSON with "Internal server error" (if the given id does not exist)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>

<a href="https://ibb.co/yq82m5f"><img src="https://i.ibb.co/m4HprtD/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/createRepository</strong></p>
<ul>
<li><strong>description:</strong></li>
</ul>
<p>used to create a public or private repository for the given user. The params needed are "userId", "publicR" (true for creating a public repository; false instead for a private repository), "repositoryName" that is the name of the repository that will be shown to the users and "autore" that contains the real name of the repository creator. Notice that the file system that we implemented, stores all folders and file locally on our server, inside the dedicated folder "BPMFiles": using this API if the user does not have already a folder for him inside the "BPMFiles" folder, this folder, named with the user id, will be created, then the folder for the new repository will be created too, named with an unique id.</p>
<p>&nbsp;Please see File System page on this Wiki for more information about our file system.</p>
<ul>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idUser (string)</li>
<li>publicR (boolean)</li>
<li>repositoryName (string)</li>
<li>autore (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with repository path information</li>
<li>Errors: JSON with "Internal server error" (if the given user id does not exist)</li>
</ul>
</li>
</ul>
<p><strong>&nbsp;</strong></p>
<p><strong>Usage example:</strong></p>

<a href="https://ibb.co/ZzzXHVS"><img src="https://i.ibb.co/N22C1sr/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/createFolder</strong></p>
<ul>
<li><strong>description</strong>:</li>
</ul>
<p>this API is used to create a folder inside a repository. The params needed are "idUser" that is the id of the current user, "idRepository" that is the id of the repository where the folder will be created, "folderName" that is the real name of the folder that will be shown to the user and "autore" that is the name of the user that is creating the folder.</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idUser (string)</li>
<li>idRepository (string)</li>
<li>folderName (string)</li>
<li>autore (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with folder information</li>
<li>Errors: JSON with "Internal server error" (if the given user id, or repository, id do not exist)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/DGZ3hdf"><img src="https://i.ibb.co/VHsXR6Y/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/createFile</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>&nbsp;this API is used to create a new file inside a repository or a folder. The params needed are "idUser" that is the id of the current user, "idRepository", "idFolder" (optional) that specifies the id of a folder where the user is creating the file (if that folder exist inside the repository), "originalName" that is the name of the file that will be shown to the users, "autore" that is the name of the user that is creating the file and "fileType" that assumes two value, "coreography" or "collaboration". This API will create a folder that is "hidden" to the user, but is used by the file system to wrap all the different versions of a single bpmn file. This API creates the file version n&deg;1. The actual name of the file, ie the one not shown to the user but used in the file system, consists of the concatenation created by a dot between the id of this hidden wrapping folder and the file version.</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idUser (string)</li>
<li>idRepository (string)</li>
<li>idFolder (string)</li>
<li>originalName (string)</li>
<li>autore (string)</li>
<li>fileType (string)</li>
</ul>
</li>
</ul>
<p>&nbsp;</p>
<ul>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with the information of the new file</li>
<li>Errors: JSON with "Internal server error" (if the given user id, repository id or file type do not exist, or the given folder id is wrong)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/BZzcvhV"><img src="https://i.ibb.co/MV2ZKzD/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/uploadFile</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>This API is used to upload a file from the user's local machine. The file thus loaded can be placed directly at the repository level or inside a folder; a new schema containing all the information it is saved in the database and the current version is 1. The request type is MULTIPART_FORM_DATA so the params are "idUser", "idRepository", "autore", "fileType" and the uploaded file "files" itself.</p>
<ul>
<li><strong>method</strong>: POST</li>
<li><strong>params to send:</strong>
<ul>
<li>idUser (string)</li>
<li>idRepository (string)</li>
<li>autore (string)</li>
<li>fileType (string)</li>
<li>files (file)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: the file is updated</li>
<li>Errors: JSON with "Internal Server Error" message</li>
</ul>
</li>
</ul>
<p>&nbsp;</p>
<p><strong>api/file/modifyBodyFile</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>&nbsp;This API is used to upload a specific version of a file from the user's local machine. The file version thus loaded need to be placed directly inside the hidden wrapping folder for that file, and is going to replace that file with the specified version; this folder can be at repository level or inside a folder. The request type is MULTIPART_FORM_DATA so the params are "idUser", "idRepository", "idFolder" (optional), "version" and the uploaded file "files" itself.</p>
<ul>
<li><strong>method</strong>: POST</li>
<li><strong>params to send:</strong>
<ul>
<li>idUser (string)</li>
<li>idRepository (string)</li>
<li>idFolder (string)</li>
<li>version (string)</li>
<li>files (file)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: "OK"</li>
<li>Errors: JSON with "Internal Server Error" message</li>
</ul>
</li>
</ul>
<p><strong>api/file/downloadFile</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>&nbsp;this API allows the user to download a specific file on his local machine. The params needed are "idFile" that is the id of the file that the user wants to download and the "version".</p>
<ul>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idFile (string)</li>
<li>version (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: the download for the indicated file starts</li>
<li>Errors: the download for the indicated file doesn't start (if the given file id does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/WxHjNJF"><img src="https://i.ibb.co/h7gwxzH/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/getAllRepo</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>this API returns a list of repository for a specific user. The param needed is "idUser".</p>
<ul>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idUser (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with all the repositories information</li>
<li>Errors: empty JSON (if the given id does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/f18cVBZ/image.png" alt="image" border="0"></a><br />

<p><strong>&nbsp;</strong></p>
<p><strong>api/file/getRepoSpec</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>&nbsp;this API returns information about a specific repository. The param needed is "id" of the desired repository.</p>
<ul>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>id (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with the repository information</li>
<li>Errors: empty JSON (if the given id does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/SKKkWp3"><img src="https://i.ibb.co/FBBQNtD/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/getAllFile</strong></p>
<ul>
<li><strong>Description</strong>: this API returns a JSON with a list of file inside a repository or a folder. The params needed are "idRepository" and "idFolder" (optional).</li>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idRepository (string)</li>
<li>idFolder (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with information for all file inside a repository or a folder</li>
<li>Errors: empty JSON (if the given ids don't exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/HPJ6v5s"><img src="https://i.ibb.co/4SQzyhG/image.png" alt="image" border="0"></a><br />


<p><strong>api/file/getAllFolders</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p><strong>&nbsp;</strong>this API returns a JSON with a list of folders inside a repository. The param needed is "idRepository".</p>
<ul>
<li><strong>method: </strong>GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idRepository (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with information for all the folders inside the repository</li>
<li>Errors: empty JSON (if the given id does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/6HPpyKY"><img src="https://i.ibb.co/pfzs1H2/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/getFolderSpec</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>&nbsp;this API returns a JSON with information about a specific folder, indicated by the param "id" for the folder.</p>
<ul>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>id (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with information for the specific folder</li>
<li>Errors: empty JSON (if the given id does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/0FWj8pw"><img src="https://i.ibb.co/wwbN3Zv/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/createNewVersion</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>this API is used for the creation of a new version for an existing file. The params needed are "idFile" and the "version". The needed "version" is the current version of the file that the user wants to upgrade: server will create a new version for the indicated file, copying the file with the version indicated and renaming it at the end with the new highest version available for that file. For example, if the user, taken a file that has 5 versions wants to create a new version starting from its version 1, will indicate "version" = 1 and the server will create a copy in the file system for that version 1 file renamed at the end with the value 6 (which indicates that version number 6 was created). That new file will be placed inside the hidden wrapping folder containing all the file versions.</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idFile (string)</li>
<li>version (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with information for the new version of the file</li>
<li>Errors: empty JSON (if the given file id does not exist in the database) / "Version does not exist" (if the given version that the user wants to copy does not exist)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/zhtwc36"><img src="https://i.ibb.co/1f4xVCz/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/modifyRepoName</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>&nbsp;this API is used to change the name of a specific repository, ie the one that is shown to the user and not the one in the file system. The required params are "idRepository" and "newRepoName".</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idRepository (string)</li>
<li>newRepoName (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with updated information for the repository</li>
<li>Errors: "Repository not found" (if the given idRepository does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/nwYjTsz"><img src="https://i.ibb.co/K5fWYjF/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/modifyFileName</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>&nbsp;this API is used to change the name of a specific file, ie the one that is shown to the user and not the one in the file system. The required params are "idFile" and "newFileName".</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idFile (string)</li>
<li>newFileName (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with updated information for the file</li>
<li>Errors: "File not found" (if the given idFile does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/WxV0P69"><img src="https://i.ibb.co/K0KDLXZ/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/modifyRepoVisibility</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>this API is used to change the visibility for a repository. The params needed are "idRepository" and "newRepoVisibility" that can assume value true (to set the repository to public) or false (to set the repository to private).</p>
<ul>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idRepository (string)</li>
<li>newRepoVisibility (boolean)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with updated information for the repository</li>
<li>Errors: "Repository not found" (if the given idRepository does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/GJG6qvj"><img src="https://i.ibb.co/FWcrFbt/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>forum di facebook</a><br />

<p><strong>api/file/modifyFolderName</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>this API is used to change the name for a folder, ie the one that is shown to the user and not the one in the file system. The required params are "idFolder" and "newFolderName".</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idFolder (string)</li>
<li>newFolderName (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with updated information for the folder</li>
<li>Errors: "Folder not found" (if the given idFolder does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/vq4W1Xb"><img src="https://i.ibb.co/1QGNZz3/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/getFileSpec</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>&nbsp;this API is used to retrive information for a specific file. The required param is the file "id".</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>id (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with file information</li>
<li>Errors: "File not found" (if the given idFile does not exist in the database)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/WWj5Xpt"><img src="https://i.ibb.co/VW59Gpm/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/getAllRepoPublic</strong></p>
<ul>
<li><strong>Description</strong>: this API is used to retrive information for all the public repository in the database. No params are needed.</li>
<li><strong>method</strong>: GET</li>
<li><strong>params to send</strong>: none</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with all public repositories information</li>
<li>Errors: none</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/Y33bBgk"><img src="https://i.ibb.co/1LLbGcq/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/deleteVersion</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>&nbsp;this API is used to delete a specific version for a file. Params needed are "idFile" and "version": the file with the indicated version and id is deleted from the file system, moreover on the file entity inside the db a deletedVersion array keeps track of every version number of the deleted file versions.</p>
<ul>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idFile (string)</li>
<li>version (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: "true"</li>
<li>Errors: none</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/WsXLC06"><img src="https://i.ibb.co/6NSkQ8m/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/exportCollection</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>this API is used to export the collection of all versions for a specific file in zip format. When the "idFile" is received, all the files on the corresponding hidden wrapping folder are zipped into an archive, named with the original file name (different from the one used by the file system).</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idFile (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: download of the zipped collection of file versions will start</li>
<li>Errors: JSON with "internal error" message if the idFile does not exist inside the db</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/g7M8VJt"><img src="https://i.ibb.co/8BDwc9P/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/moveFile</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>&nbsp;this API is used to move a specific file from a specific location to another location of the same repository. The params needed "idUser", "idRepository", "idFolder" (optional) are related to the destination where the user want to move the file; instead "idFile" and "paths" are params that are related to the id of the file that the user is moving and the path where the moving file is located, respectively.</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idUser (string)</li>
<li>idRepository (string)</li>
<li>idFolder (string)</li>
<li>idFile (string)</li>
<li>paths (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: the file is correcly moved</li>
<li>Errors: the wrong path, if almost one of the id passed is not correct</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/Tk6jzSQ"><img src="https://i.ibb.co/L8mj4WT/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/deleteFile</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>this API is used to delete a file. Removing a file means remove entirely the hidden wrap folder and all the file inside this folder (the different versions of the file). Params needed are "idFile" that is the actual name of the hidden folder, "idRepository", "idUser" and "idFolder" that is optional (use only if the file is inside a folder).</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idRepository (string)</li>
<li>idUser (string)</li>
<li>idFolder (string)</li>
<li>idFile (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: the file (so the hidden wrapping file versions folder) is correcly deleted</li>
<li>Errors: JSON with "Internal Server Error" if one of the given ids does not exist</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/PzVV02X"><img src="https://i.ibb.co/7N00L3M/image.png" alt="image" border="0"></a><br />

<p><strong>api/file/addValidity</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>given an "idFile", this API is going to update information about "soundness", "safeness" and "validity" for that file.</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idFile (string)</li>
<li>soundness (string)</li>
<li>safeness (string)</li>
<li>validity (boolean)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: JSON with updated file information</li>
<li>Errors: JSON with "Internal Server Error" if the given id does not exist</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/XDhyT9R"><img src="https://i.ibb.co/gd5vCGK/image.png" alt="image" border="0"></a><br />

<p><strong>api/share/repository</strong></p>
<ul>
<li><strong>Description</strong>:</li>
</ul>
<p>this API is used to share a repository. The visibility of the specified repository will be set to public, while an email is sent to the email of the user which we want to share the repository to, and contains the link that points to this shared repository. Params needed are the "idRepository" and the "emailTo".</p>
<ul>
<li><strong>method</strong>: GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idRepository (string)</li>
<li>emailTo (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: "true" (the email is sent to the user)</li>
<li>Errors: "Repository not found" (if the idRepository does not exist in the database) / JSON "Internal Server Error" (if the email could not be sent)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/sRs0pg3"><img src="https://i.ibb.co/C8Vkpw0/image.png" alt="image" border="0"></a><br />


<p><strong>api/share/file</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>&nbsp;this API is used to share a file. For doing that, a new public repository is created, the file (so the hidden folder with all the versions of that file) is copied into that new repository, while an email is sent to the email of the user which we want to share the file to, and contains the link that points to this shared repository with the copy of the specified file. The params needed are "idFile" (file to share), "emailTo", "repositoryName" (the name of the new repository that will be created), "idUser" (id of the user folder where we want to create the new repository) and "autore" (of the new repository).</p>
<ul>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>idFile (string)</li>
<li>emailTo (string)</li>
<li>idUser(string)</li>
<li>repositoryName (string)</li>
<li>autore (string)</li>
</ul>
</li>
<li><strong>response:</strong>
<ul>
<li>Success: "true" (the email is sent to the user)</li>
<li>Errors: "File not found" (if the idFile does not exist in the database) / JSON "Internal Server Error" (if the email could not be sent)</li>
</ul>
</li>
</ul>
<p><strong>Usage example:</strong></p>
<a href="https://ibb.co/rw65wD3"><img src="https://i.ibb.co/crF2r4w/image.png" alt="image" border="0"></a><br />


<p><strong>/api/modelcheck/upload</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>Run a DFS algorithm on the models to generate the related LTS contained in the .aut files.</p>
<ul>
<li><strong>method:</strong> POST</li>
<li><strong>params to send:</strong>
<ul>
<li>collaboration (File)</li>
<li>choreography (File)</li>
</ul>
</li>
<li><strong>response:</strong></li>
</ul>
<p>The result is a JSON File if the response is success. In the Json file there are two fields:</p>
<ul>
<li>choreography (that contain the choreography&rsquo;s name of the .aut file)</li>
<li>collaboration (that contain the collaboration&rsquo;s name of the .aut file)</li>
</ul>
<p>Return 500 Internal Error, if an error occurs.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p><strong>/api/modelcheck/download</strong></p>
<p><strong>&nbsp;</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>Download the .aut file whose name is specified as a parameter in the "filename" and a boolean to specify if is a collaboration or a choreography model..</p>
<ul>
<li><strong>method:</strong> GET</li>
<li><strong>params to send:</strong>
<ul>
<li>filename ( contain the String of name of the .aut file)</li>
<li>collaboration ( is a boolean, true if is a collaboration file, false if is a choreography file)</li>
</ul>
</li>
<li><strong>response:</strong></li>
</ul>
<p>Download the file in your system</p>
<p><strong>&nbsp;</strong></p>
<p><strong>/api/modelcheck/check_equivalence</strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>Use the "ltscompare" executable of the MCRL2 tool to perform the equivalences Trace, Branching and Bisimulation between models, with or without Weak.</p>
<ul>
<li><strong>method:</strong> POST</li>
<li><strong>params to send:</strong>
<ul>
<li>weak (boolean, true o false)</li>
<li>equivalence ( contain &ldquo;Trace&rdquo;, &ldquo;Branching&rdquo; or &ldquo;Bisimulation&rdquo; value)</li>
<li>collaborationPath (name of .aut collaboration file)</li>
<li>choreographyPath (name of .aut choreography file)</li>
</ul>
</li>
<li><strong>response:</strong></li>
</ul>
<p>Return a Json object that contain the following fields: &ldquo;state&rdquo;,&rdquo;resultState&rdquo;,&rdquo;command&rdquo;,&rdquo;log&rdquo;,&rdquo;result&rdquo;,&rdquo;counterExample&rdquo;</p>
<p><strong>&nbsp;</strong></p>
<p><strong>/api/modelcheck/mergemodel </strong></p>
<ul>
<li><strong>Description:</strong></li>
</ul>
<p>It takes 2 collaboration files as input generates a file that corresponds to the merge of the two files, if they meet certain requirements.</p>
<p>Connect a task sender of one file with the task receiver of the other file via message flow only if the message flows have the same label on both files.</p>
<ul>
<li><strong>method:</strong> POST</li>
<li><strong>params to send:</strong>
<ul>
<li>sender (sender collaboration file)</li>
<li>receiver (receiver collaboration file)</li>
</ul>
</li>
<li><strong>response:</strong></li>
</ul>
<p>- File containing both models linked via messageFlow</p>
<p>- If the models have a different number of message flows -&gt; returns BadRequest 400 with a message</p>
<p>- A name of a message flow of the first model is not present in the second model -&gt; returns BadRequest 400 with a message</p>
<p>- A name of a message flow of the second model is not present in the first model -&gt; returns BadRequest 400 with a message</p>
<p>- The name is present but the message flow sender of one model does not have the respective receiver in the other model (and vice versa) -&gt; returns BadRequest 400 with a message</p>
<p>&nbsp;</p>
<p>&nbsp;</p>

