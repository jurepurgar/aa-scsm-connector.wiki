## Components

Azure Automation connector for SCSM management pack mostly consists of following components:

###Classes:

**Azure Automation Runbook Activity (PurgarNET.AAConnector.RunbookActivity):** TODO

### Workflows:

**Azure Automation Start Runbook Workflow (PurgarNET.AAConnector.StartRunbookWorkflowRule):** This workflow is triggered for every instance of PurgarNET.AAConnector.RunbookActivity when it's Status property is changed from not Active to Active. Workflow retreives values for mapped parameters and reates a new Job (starts runbook) in Azure AUtomation.   

**Azure Automation Jobs Monitor Workflow: (PurgarNET.AAConnector.MonitorJobsWorkflowRule)** This workflow is triggered every 5 minutes. It is responsible for checking job execution in Azure Automation. When job status changes it updates activity instance properties to reflect the actual job status in Azure Automation (completed, failed, etc.)

### Secure references: 

TODO


