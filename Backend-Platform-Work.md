In order to create a digital platform that would allow for more stability, flexibility, and community participation going forward, in 2018 we undertook a complete re-write of the existing BOP Digital Platform.  

But first, a pro-bono contributor, [@ghetzel](https://github.com/ghetzel), conducted an analysis of the existing platform to help BOP staff understand what the original contractors had delivered, since this documentation did not exist. This included:

* Providing background information on the project the original platform is forked from, MEAN.JS, and detailing challenges experienced by the tech community with the frontend framework, AngularJS version 1.
* Review of existing Amazon Web services configurations.
* Creation of a service delivery architecture diagram:
![service delivery architecture diagram of the original platform](https://raw.githubusercontent.com/BillionOysterProject/digital-platform-beta/master/frontend/assets/img/infra-diagram.png)


Next, we identified goals for the new platform architecture, including:

* the ability to swap out/add new databases
* a language-agnostic templating engine that would allow BOP to find frontend developers 