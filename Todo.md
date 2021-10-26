Welcome to the my_netia_client wiki!


TODO :
- Manage error when public key become wrong (e.g. server restarted since the last resquest) => store the query ->  init() (ask for server public key) -> make the query
- Add Singleton pattern on each class that need it (Client, Server, ...)
- Manage database user's right inside the app (disable features like update, delete, add, ... if the user doesn't have access to it inside the db)
- Show something different inside the cell_screen with the cell currently selected