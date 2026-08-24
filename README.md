# Automated-Network-Request-Management-in-ServiceNow
# ServiceNow Network Request Management

## 📌 Project Overview

The **Network Request Management** project is a ServiceNow workflow automation project designed to manage network-related requests efficiently.

The project automates the process of receiving a network request, storing request details, obtaining approvals, creating network tasks, updating records, and sending email notifications to the required users.

## 🎯 Objectives

* Automate the network request approval process.
* Store network request information in a database table.
* Send email notifications automatically.
* Create network tasks after request approval.
* Update request and task records automatically.
* Handle both approved and rejected requests.

## 🛠️ Technologies Used

* **ServiceNow Developer Instance**
* **Workflow Studio**
* **Service Catalog**
* **Flow Designer**
* **ServiceNow Tables**
* **Email Notifications**
* **GitHub**

## 🔄 Workflow

The main workflow of the project is:

```text
Service Catalog Request
        ↓
Get Catalog Variables
        ↓
Create Network Database Record
        ↓
Send Email
        ↓
Ask for Approval
        ↓
   Request Approved?
      /       \
    Yes        No
     ↓          ↓
Update       Send Rejection
Database        Email
     ↓          ↓
Create       End Flow
Network Task
     ↓
Send Email
     ↓
Ask for Approval
     ↓
Check Status
     ↓
Update Network Task
     ↓
Send Email
     ↓
End Flow
```

## 📋 Main Components

### 1. Get Catalog Variables

Retrieves the information entered by the user through the Service Catalog request.

### 2. Create Network Database Record

Stores the submitted network request information in the Network Database table.

### 3. Send Email

Sends an email notification to the appropriate user or administrator.

### 4. Ask for Approval

Sends the network request for approval.

### 5. Update Network Database Record

Updates the network request after the approval decision.

### 6. Create Network Task Record

Creates a new network task after the network request has been approved.

### 7. Update Network Task Record

Updates the network task based on its status.

### 8. Rejection Handling

If the request is rejected, an email notification is sent and the flow ends.

## 🗂️ Project Structure



## ✅ Key Features

* Service Catalog integration
* Automated approval process
* Automated email notifications
* Database record creation
* Network task creation
* Record updates
* Approval and rejection handling
* Workflow automation

## 🧪 Testing
view demo
https://dev404409.service-now.com/now/workflow-studio/builder%3Ftable%3Dsys_flow_context%26sysId%3D5e18ab0b82368f10a3c10053f8be0399%26


The workflow should be tested using different scenarios:

### Approved Request

```text
Request → Approval → Approved
        → Database Updated
        → Network Task Created
        → Task Approval
        → Task Updated
        → Notification Sent
```

### Rejected Request

```text
Request → Approval → Rejected
        → Rejection Email
        → End Flow
```

## 🚀 Future Enhancements

* Add automatic task assignment to network engineers.
* Add priority-based task assignment.
* Add SLA tracking.
* Add dashboards for network requests.
* Add additional approval levels.
* Add reporting and analytics.

## 👨‍💻 Project
view demo link:
https://dev404409.service-now.com/sp?id=index

**Project Name:** Network Request Management System

**Platform:** ServiceNow Developer Instance

**Development Tool:** Workflow Studio

**Repository:** GitHub

## 📄 License

This project is created for educational and learning purposes.
