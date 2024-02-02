**Status:** In Progress / ~~Ready for Dev~~ / ~~Complete~~

**Impact:** ~~Low~~ / ~~Medium~~ / High

**Lead Developer:** Tom Dowling

**Code Reviewer:** N/A

**Stakeholders:** N/A

**Resources:** [React Router](https://reactrouter.com/en/main)

***

## The Feature
Creating routing to the application so that you can go in and see more details on a film. This will be using the api to get all the details. We will want to display the title, image, description, rating and actors/actresses in some form. We will need to research and add a routing solution as well loading state for the page and fetching from the url parameter. See what info we can get on the characters, such as the name, real name and maybe photo? This will depend on the api though

## Prerequisites
API needs to be in place beforehand for the dynamic id data fetching
Need to add remix for routing, but we don't need any private routes so it should be simple making the details page as /details/{{id}}.

## User Stories
As a user, I can click through from the homepage to a details page
As a user, I can see an error page when no details are found
As a user, I can see the loading state while the details are fetched
As a user, I can see the image, title, rating and description of the film/tv show
As a user, I can see the actors/actresses looped through displaying some info on them
As a user, I can’t see the actors/actresses if none are returned from the api
As a user, I can open a details page directly from the url
As a user, I can go back the homepage


## Designs
N/A

## Stakeholder sign-off
N/A






