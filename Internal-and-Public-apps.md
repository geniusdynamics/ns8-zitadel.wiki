There are two types of applications:

Internal - Things like monitoring and management systems (think: Grafana, ArgoCD, ...)
Public - Hosted public third party applications (think: Docspell, Miniflux, ...)
Similarly, there are two kinds of users:

Internal users - They must authenticate via ZITADEL (with higher enforced security standards), and should have access to both Internal and Public applications.
Public users - They may sign up themselves using username/password, or optionally via a social login provider. They may only have access to Public applications; access to those should be granted automatically for all users. No Federation or similar will happen here.


Answer

I would set up 3 organizations.

Admin: with the ZITADEL projects and maybe an admin user, just to ensure you always have access and do not missconfigure anything there.
Your own organization: Here I would add your internal users and all the projects internal and external
The projects that should also be available to the other user can be granted to the 3rd organization
Public user org, this organization I would mark as default organization. The settings of the default organization are shown per default when you redirect to the login.
You can configure the idps you need on this organization and allow registration
After that you need to consider some thing, do you have specific roles on the project that you want to give the users? If yes you will have to add the roles to the project and also grant them the the other users. You can automatically add that with a custom action, (javascript snippet https://zitadel.com/docs/apis/actions/code-examples#add-grants-to-users)
You can either check the roles in your applications, or you can configure ZITADEL to check if the project or an authorization is existing for the user who wants to authenticate:
image
https://github.com/zitadel/zitadel/discussions/8263