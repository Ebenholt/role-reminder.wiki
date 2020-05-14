# High level architecture

Server with database(sqlite?).
gRpc used for communication with database, gui and clients.
Clients can register as reminders(mail, chat, gui, etc.)
Clients can register as verifiers(check if task has been performed)
Clients can register as role_providers(localdb, ldap, etc)


## Server API:
### Gui related
* GetTasks() -> list of task ids
* GetTask() -> description, periodicity, role, role_provider, reminder_client, verifier_client 
* Add task (description, periodicity, role, role_provider, reminder_client, verifier_client)
* Edit task (taskId, description, periodicity, role, role_provider, reminder_client, verifier_client) 

### Reminder client related
* Register (client gui name, host, port)
* Remind() -> stream : description, periodicity, role, userInformation(what?)

### Verifier client related
* Register (client gui name, host, port)
* Verify(stream: isTaskDone) -> stream : taskId, userInformation 

### Role provider related
* Register (provider gui name, host, port)
* GetRoleUsers(stream: userInformation) -> stream : role


