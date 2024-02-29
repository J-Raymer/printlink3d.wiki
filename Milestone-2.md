# Milestone 2

## February 20th Meeting Notes

Customers and Printers will use the same website, but with different options on the nav bar

**The profile page will have:**
- Name
- Email
- Avatar with option to upload your own profile picture

**In settings:**
- Printers can set a drop off area
- Customers can set a pick up area
- These work in the same way, just called different things

**Job Board:**
- Anyone can see the job board without having to log in
- Once a job is selected, user is prompted to login
- Can filter by material, color, dimensions, volume, and completion date

**Job Details Page**
- Job Details
- Chat Room
- Status bar for job completion

**Job Creation Page:**
- Stick with plastic for material. Could introduce PETG plastic
- Submenu for advanced settings
- Color
- Complete by date
- Customers are prompted to login before creating a post

## February 28th Meeting Notes

### Milestone 2 rubric/requirements discussion
- Need to host a live site:
	- github pages will work for the moment
	- need to research how to host if the site scales up
	
- Need to reach customers for feedback:
	- Post live hosted demo for class to evaluate. They are good candidates b/c they have buy-in from being the class, but are relatively impartial
	- Daniel reached out to person on uvic reddit looking for printing service to potentially get their feedback in the future.
	
- Need product page
	- product page was missing from our milestone 1 submission
	- make github README fit requirements


### Milestone 2 features discussion
- Designs & designers page
	-> Create how to page with links for users looking to print something, but not knowing how to find or create a STL file
	-> This is important based on mentor feedback from milestone 1 presentation
	-> Add designer persona to road map to indicate that we are considering the use case
	
- Google maps api
	- Dylan researching integration
	- Use circle intersection to match printers and customers
		- Same method used by Facebook marketplace
		- Allows printers to filter by radius when browsing jobs
		- If customers only want delivery, then their radius would be small
- Profile page
	- Settings page to modify account will be needed in the future
	
- Order details page
	- Mock chat feature for Milestone 2
		- Firebase has features for chat implementation in the future
	- Need to see order status
	- Mockups on figma
	
- 3d viewer
	- James currently implementing
	- Should capture and use snapshot from model view for job thumbnail to reduce resource usage
	
- Upload process
	- Matt currently updating
	- Need to simplify based on mentor feedback. Technical details will be hidden in advanced tab
	- Add material descriptions similar to makexyz site, but start with default plastic option
	- Add comment box to communicate details about print
	
- Authentication
	- Joey currently implementing
	
- Other Todo
	- Login page
	- Profile page
	- Unify style across site
	- Write questions for mentors for Fridays class





