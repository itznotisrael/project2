# Anime Explorer

## Live Demo

- https://anime-explorer-9y7b.onrender.com/

## Project Overview

- Anime Explorer is a data-driven web application designed to make discovering and browsing anime more interactive.

- The application connects to the AniList GraphQL API to retrieve anime information, including titles, cover artwork, average scores, popularity rankings, and links to individual AniList pages.

- Rather than displaying a static collection, Anime Explorer dynamically retrieves and renders anime entries based on the user's selected preferences.

- The project combines backend application infrastructure, external API integration, asynchronous JavaScript, and responsive frontend development to create an interactive anime discovery experience.

## Features
- List the features used in the project
    - **Dynamic Anime Database**:
        - Integrates the AniList GraphQL API to retrieve anime information.
        - Displays anime titles, cover artwork, average scores, and popularity rankings.
        - Retrieves 25 anime entries per API request.
        - Supports additional pagination through a Load More button.

    - **Anime Format Filtering**:
        - Filter the anime collection by five formats:
        - TV, Movie, Special, ONA, OVA
    - **Sorting Functionality**:
        - **Score**: Highest-rated anime first.
        - **Popularity**: Most popular anime first.
        - **Title**: Alphabetical order.
    - **Grid and List Viewing**
        - Switch between two presentation modes:

        - **Grid View:** Displays anime through a visual card-based layout.
        - **List View:** Presents anime in a compact horizontal layout.

        - Keyboard shortcuts provide additional navigation:

        - **G**: Switch to Grid View.
        - **L**: Switch to List View.
    - **Interactive Anime Cards**
        - Each anime entry includes:
        - Anime cover artwork.
        - Entry number.
        - Anime title.
        - Average score.
        - Popularity ranking.
        - External link to view additional information on AniList.
    - **User Interface and Accessibility**
        - Animated background with a subtle grid effect.
        - Gradient typography and glowing interface elements.
        - Animated card entrances and hover interactions.
        - Loading indicators during API requests.
        - Error messaging when anime data cannot be retrieved.
        - Responsive layouts for desktop and mobile devices.
        - Reduced-motion support for users who prefer fewer animations.
        - Keyboard shortcuts that avoid interfering with form inputs.

## Technologies Used

- List the technologies and tools used in the project:
    - **Languages**:
        - HTML(Application structure and semantic markup)
        - CSS(Responsive layouts, animations, and visual styling)
        - JavaScript(Application logic and interactive functionality)
        - Node.js(Server-side JavaScript runtime)
        - Express.js(Backend application framework)
    
    - **Libraries**:
        - Handlebars(Dynamic HTML templating)

    - **APIs**: 
        - AniList GraphQL API(External anime data retrieval)
        - Fetch API(Asynchronous GraphQL requests)

    - **Others**:
        - Render(Application deployment and hosting)

## Future Enhancements

    - Add search functionality for anime titles.

    - Introduce genre and release-year filtering.

    - Develop dedicated anime information pages.

    - Add watchlists and favorite collections.

    - Implement persistent user preferences.

    - Introduce more advanced pagination controls.

    - Improve API request caching and error recovery.
