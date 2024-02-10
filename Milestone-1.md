A place for all documentation regarding milestone 1.

# Meeting Notes January 31, 2024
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

# Interview Questions

### Interview Primer:

## Printer Questions:

#### App / Feature-Set
- Walk me through the steps you take to 3d print something (with jargon)
- Do you often have to reprint something due to a failure of any kind?
- What frustrates you in regards to owning a 3d printer
- If you were to get a printing job from the website, what information would you NEED? 
- What information isn't necessary but would be a bonus to have?

#### Persona Building
- Why did you buy a 3d printer?
- Do you feel satisfied with how often you use your 3d printer?
- What other hobbies do you have that your 3d printer helps with?
- What’s your job / school major?

## Printee Questions:

#### App / Feature-Set
- Do you remember the last object you wish you could have printed?
- If you didn't print it, what stopped you from getting it printed?
- If you did, what steps did you take to acquire it?
- What frustrated you about the above process?

#### Persona Building
- What hobbies do you have that having 3d prints could assist with?
- Have you ever had something break in such a way that having a 3d print could fix it?
- What’s your job / school major?


# Meeting Notes 2024-02-07

### Mockups
Add more color such as color gradient to nav bar

Add email field for job creation

### Cost
Printee sets the price

### Market research
Competitor: https://printathing.com/

### Other
For the MVP, share emails

Continue using Firebase

Remove the API repo and combine with main repo

For github process, create a branch for each issue and submit a PR

We should separate issues into React components






