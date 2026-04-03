# Vacation Tracking System
## Vision:
The vacation tracking system empowers employees to easily manage their vacation, sick leave, and personal time off without requiring deep knowledge of company policies. It decreases the communication between employees and managers, reducing administrative and informal interactions overhead and accelerating the leave approval process to improve the internal business process of the organization.

## Function Requirements:
- The system shall allow employees to submit vacation, sick leave, and personal time-off requests.
- The system shall validate leave requests in accordance with company policies.
- Provide access to requests for the previous calendar year.
- Allow vacation requests to be made up to the next year and half in the future.
- Enable manager’s approval for the non-managerial employees.
- Use e-mail notification to request manager approval.
- Notify the Employees for request status changes.
- Allow managers to directly award personal leave time (with system limits).
- HR and system administrators can override all actions restricted.
- Keep activity logs for all transactions.
- Provide web service interface with other internal systems to query any given employees vacation requests
- Provide interface with HR Legacy system to retrieve required employee information and changes

## Non-Functional Requirements: 
- The system must be easy to use
- doesn't require any deep knowledge of company policies.

## Constrains
- Use existing hardware and middleware
- Access request for the previous vacations limited only for 1 year
- Future requests limited only for one year and half

## Use Case - Mange Time
### Flow chart:
<img width="988" height="1361" alt="MangeTimeFlowchart" src="https://github.com/user-attachments/assets/0e3ecf47-c9fc-4e5e-8a99-97533b0e38f4" />

### Sequence Diagram:
<img width="860" height="1161" alt="SequenceDiagram" src="https://github.com/user-attachments/assets/a7b2665a-62da-4166-a296-95a564068a02" />

### PsudoCode:
```
Login to the system
Retrive User's Data
Display main menu: 
    1- View balance & requested vacations
    2- Request vacations
    3- View pending requests from employees (only if the user is a manger)

Input User_action
if (User_action == 1 ):
    Display User's avlable balance and the requested vacations until the last year
if (User_action ==2 ):
    Display vacation types
    Select vacation type
    Display available time to request vacation (up to 1.5 year in the future)
    Input the required time and date
    Validate input
        if input is invalid time Then:
            Display Error message
            Ask the user to edit or cancel
            if cancel Then:
                return to the home page
            if Edit Then:
                re-enter the detials
        else if input is valid:
            
            if required manger approval:
                Send e-mail to the manger
                mark request as pending
            else :
                mark request as approved automatically
if (User_action == 3):
    Display Pending Requests from the employees
    Select Request
    if approved:
        update vacation request to approved
    else:
        update vacation request to rejected
    
    Notify the employee.
```
