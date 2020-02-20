Server part is built using <b>Java Spring WebFlux</b> and <b>Maven</b>. Maven is a project management tool which encompasses a project object model, a set of standards, a project life cycle, a dependency management system, and logic for executing plugin goals at defined phases in a life cycle. Instead of downloading and placing the jars manually in the project, we use Maven to automate the process. Maven defines the dependencies in the <b>pom.xml (Project object model) </b>, which is located at the root application level:


<a href="https://ibb.co/L6rTF8t"><img src="https://i.ibb.co/Cv6jcz7/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>forum di facebook</a><br />


<p>Other than dependency management, Maven helps in cleaning and building the project. It is incorporated in Eclipse and can be used as well via command prompt.</p>
<p>&nbsp;</p>
<p>To obtain a non-blocking web stack to handle concurrency with a small number of threads and scale with fewer hardware resources, we used Java Spring WebFlux, in particular we used a Functional Endpoints programming model: Lambda-based and functional programming model, with set of utilities that the application can use to route and handle requests.</p>
<p>&nbsp;</p>
<h3><strong>Server architecture</strong></h3>

<a href="https://ibb.co/cDy8PVN"><img src="https://i.ibb.co/Tmw0ZdH/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>forum di facebook</a><br />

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
