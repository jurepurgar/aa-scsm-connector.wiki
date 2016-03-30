## Internet Access

### Operator console computer

Computer running SCSM console has to have access to following urls:

- https://login.microsoftonline.com/*
- https://graph.windows.net/*
- https://management.azure.com/*

Please note that above domains resolve to multiple IP addresses. Proxy is currently not supported. 


### Management server

Computer running SCSM workflows has to have access to following urls:

- https://login.microsoftonline.com/*
- https://management.azure.com/*

Please note that above domains resolve to multiple IP addresses. Proxy is currently not supported. 

## Permissions

To configure the connector you have to be a member of "Global Admin" organizational role in Azure Active Directory associated to your Azure subscription and a member of "Administrators" role on your SCSM environment.

To create Azure Automation activity templates in SCSM you have to have at least "Reader" access to Azure Automation Account.    