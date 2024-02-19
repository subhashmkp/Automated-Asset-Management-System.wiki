Welcome to the Automated-Asset-Management-System wiki!

# Automated Asset Management System
This ServiceNow project uses magic (Apps Studio & Flow Designer) to track your stuff. ️ Never lose an asset again! Build custom dashboards (UI Builder) & chat with Now Assist for updates.  Let's optimize efficiency & save $$!  #servicenow #sideproject

* Create a system in App Engine Studio to track and manage IT assets using APIs and data sources.
* Design dashboards in UI Builder for asset visibility, lifecycle management, and maintenance scheduling.
* Implement approval workflows in Flow Designer for asset requests and changes.
* Integrate Now Assist to allow users to report issues, request new assets, and track updates.

## Core Tables:

**Assets:** Contains basic information like asset ID, type, manufacturer, model, purchase date, warranty details, location, custodian, etc.

**Transactions:** Tracks movement of assets, including checkouts, check-ins, transfers, and disposals.

**Maintenance:** Logs maintenance activities like scheduled services, repairs, replacement parts, and costs.

### Transaction Table Fields for Asset Management System:
Essential Fields:
Transaction ID: Unique identifier for each transaction.
Asset ID: Foreign key referencing the specific asset involved.
Transaction Type: Categorization of the action (e.g., checkout, check-in, transfer, disposal).
Transaction Date: Date and time of the transaction.
User: Reference to the user involved (e.g., who checked out the asset).
Department: Department associated with the transaction (optional).
Location: Current location of the asset after the transaction (optional).
Quantity: If relevant, number of assets involved (default 1).

Additional Fields (Depending on Needs):
New Location: Destination of the asset after a transfer.
Reason: Explanation for the transaction (optional).
Notes: Additional comments or details about the transaction.
Cost: Associated cost with the transaction (e.g., shipping, repair).
Approval Status: Workflow management for critical transactions.
Document Reference: Link to related documents (e.g., checkout/return forms).

Advanced Fields:
Condition Assessment: Pre/post transaction assessment of asset condition.
Serial Number: Track individual units if multiple assets of the same type exist.
Calibration Status: If relevant, track calibration dates and status.
Warranty Information: Manage warranty details for specific transactions.
Custom Fields: Add fields specific to your unique asset types or workflows.

### Maintenance Table Fields for Asset Management System:
Essential Fields:
Maintenance ID: Unique identifier for each maintenance activity.
Asset ID: Foreign key referencing the specific asset being maintained.
Maintenance Type: Categorization of the activity (e.g., scheduled service, repair, calibration).
Start Date: Date and time the maintenance began.
End Date: Date and time the maintenance was completed (optional).
Performed By: User or technician responsible for the work.
Status: Current status of the maintenance activity (e.g., open, in progress, completed).
Cost: Associated cost with the maintenance (e.g., parts, labor).

Additional Fields (Depending on Needs):
Description: Details of the work performed.
Parts Used: List of parts replaced or used during the maintenance.
Notes: Additional comments or observations about the activity.
Priority: Level of urgency for the maintenance work.
Downtime: Duration of asset unavailability due to maintenance.
Next Due Date: Scheduled date for the next maintenance activity.
Warranty Claim: Flag indicating if the work was covered under warranty.
Document Reference: Link to related documents (e.g., work orders, invoices).

Advanced Fields:
Readings/Measurements: Capture specific readings or measurements taken during maintenance.
Before/After Photos: Visual documentation of the asset's condition.
Manufacturer Recommendations: Reference to recommended maintenance procedures.
Preventative Maintenance Plan: Link to the asset's specific maintenance plan.
Custom Fields: Add fields specific to your unique asset types or maintenance procedures.