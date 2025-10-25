# Travlr Getaways — README + Module 8 Journal

## Project Overview

Travlr Getaways is a MEAN-stack project with two UIs:

Public site: Express + Handlebars, server-rendered pages.

Admin SPA: Angular, Bootstrap-based, calls the same REST API.

## How to run

### Backend (Express):

npm install

Copy .env.sample to .env, set JWT_SECRET=your_secret_here

npm start (http://localhost:3000
)

Frontend (Angular admin):

cd app_admin

npm install

ng serve -o (http://localhost:4200
)


## Architecture

**Compare and contrast the types of frontend development you used in your full stack project, including Express HTML, JavaScript, and the single-page application (SPA).**  
The customer-facing site uses Express with Handlebars to render HTML on the server. That flow is straightforward: routes → controller → HBS template → HTML. It’s fast for first load and keeps markup consistent with the existing CSS. The SPA uses Angular to render in the browser. It organizes UI as components, handles routing client-side, and calls the API directly for data. Express HBS is simple and stable for read-only pages; Angular adds richer interactions, form handling, and state without full page reloads.

**Why did the backend use a NoSQL MongoDB database?**  
Trips are document-like and fit a flexible schema. MongoDB stores each trip as a JSON-style document, which matches how the API sends and receives data. It’s easy to evolve fields (like adding perPerson or start) without migrations. Mongoose gives validation and simple CRUD, which kept backend code small.

## Functionality

**How is JSON different from JavaScript and how does JSON tie together the frontend and backend development pieces?**  
JSON is a data format (strings, numbers, booleans, arrays, objects) with strict syntax. JavaScript is a programming language. The API returns JSON; Angular’s HttpClient parses it into objects; Express also sends JSON from Mongoose queries. Using JSON means both UIs and the API share the same shape for a trip, so data flows cleanly from database → API → browser and back.

**Provide instances in the full stack process when you refactored code to improve functionality and efficiencies, and name the benefits that come from reusable user interface (UI) components.**  
I moved trip rendering into a trip-card component and kept listing logic in trip-listing. That removed duplicate markup and made it easy to change the card once and update everywhere. I also extracted API calls into TripDataService, which centralized endpoints and later made it straightforward to add login, register, and updateTrip. Reusable components reduced errors, simplified styling, and made testing smaller pieces easier.

## Testing

**Methods for request and retrieval necessitate various types of API testing of endpoints, in addition to the difficulties of testing with added layers of security. Explain your understanding of methods, endpoints, and security in a full stack application.**  
GET reads data: /api/trips, /api/trips/:tripCode. POST adds a trip. PUT updates a trip by tripCode. These live behind Express routes and call Mongoose. After adding security, write operations require a valid JWT. I tested public GETs directly in the browser and Postman. For secured endpoints, I first called /api/login or /api/register to get a token, then sent the token as a Bearer header when doing POST/PUT. On the SPA, a JWT interceptor attached the header automatically when logged in. Common issues included 401 Unauthorized (missing or expired token), 400 Bad Request (validation or duplicate code), and 404 (trip not found).

## Reflection

**How has this course helped you in reaching your professional goals? What skills have you learned, developed, or mastered in this course to help you become a more marketable candidate in your career field?**  
I can now take a feature from database to API to UI on my own. I practiced Express routing, Mongoose schemas, and Angular components/services. I learned how to build a REST API, consume it in a SPA, and secure write operations with JWT. I also picked up practical debugging habits with Postman and browser dev tools. The project structure, Git branching, and the shift from server-rendered views to a client SPA are skills I can show in a portfolio and apply on a real team.
