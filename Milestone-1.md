A place for all documentation regarding milestone 1.

# Meeting Notes - January 31

## Job Workflow
Backend: storage bucket for jobs + job status

Frontend: interactive front end

Workflow for customer: Prompted with "Are you a customer or a printer" => Dropbox for STL => Filters for material/Infill/Radius => Calculate Price => Confirm listing => Receive Job Status Email

Workflow for printer: Prompted with "Are you a customer or a printer" => Filter for material/Infill/radius => brought to a list of jobs => select job => Share emails => job is deleted from market

## Tech Stack
### Frontend
TypeScript with React
Bootstrap for CSS framework
Figma for Mockups

### Backend
Firebase

### Dev Environment
Docker


## Backend
Job ID

    - STL
    - Customer email
    - Printer email
    - Filters
        - Radius (int)
        - Material (string)
        - Infill (float)
    - Cost (3-4x)

List of materials gotten from backend


