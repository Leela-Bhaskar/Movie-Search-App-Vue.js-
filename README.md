Vue.js Movie Search App
A simple and elegant movie search application built with Vue.js and styled with Tailwind CSS. This app utilizes the OMDb API to fetch and display movie details dynamically. It's a great example of a reactive, single-page application (SPA).

🌟 Key Features
Movie Search: Quickly search for any movie by its title.

Dynamic Details: View comprehensive movie information including:

Poster

Title and Year

Maturity Rating (Rated) and Runtime

Ratings from multiple sources (e.g., IMDb, Rotten Tomatoes)

Plot summary

Genre tags

Responsive Design: A clean and modern interface that looks great on both desktop and mobile devices, thanks to Tailwind CSS.

Reactive UI: The user interface updates instantly with loading indicators and error messages, providing a smooth user experience.

Default Movie on Load: A default movie is fetched and displayed when the application first loads.

Error Handling: Gracefully handles cases where a movie is not found or if there's an issue with the API request.

Image Fallback: Displays a placeholder image if a movie poster is not available.

🛠️ Technologies Used
Vue.js (v3): A progressive JavaScript framework for building user interfaces.

Tailwind CSS: A utility-first CSS framework for rapid UI development.

OMDb API: The Open Movie Database API for sourcing movie data.

🚀 Getting Started
To get a local copy up and running, follow these simple steps.

Prerequisites
You don't need any complex dependencies or build tools to run this project. All necessary libraries (Vue.js and Tailwind CSS) are included via a CDN. You will, however, need a modern web browser.

Installation & Setup
Clone the repository:

Bash

git clone https://github.com/your-username/your-repository-name.git
Navigate to the project directory:

Bash

cd your-repository-name
Get your OMDb API Key:

Visit http://www.omdbapi.com/apikey.aspx to get your free API key.

Add your API Key:

Open the index.html file in your code editor.

Locate the following line within the <script> tag:

JavaScript

apiKey: '2c5d90d1', 
Replace '2c5d90d1' with your personal OMDb API key.
