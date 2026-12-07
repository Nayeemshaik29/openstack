<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Full Stack Open: solutions move from React to Node, Redux and hooks.">
  </picture>
</p>

My work through the University of Helsinki's [Full Stack Open](https://fullstackopen.com) course. Each part has its own folder with the exercises I built.

![React](https://img.shields.io/badge/React-16-14213D?logo=react&logoColor=FCA311)
![Node](https://img.shields.io/badge/Node.js-Express-14213D?logo=nodedotjs&logoColor=FCA311)
![Redux](https://img.shields.io/badge/Redux-14213D?logo=redux&logoColor=E5E5E5)
![Course](https://img.shields.io/badge/course-Full_Stack_Open-14213D?labelColor=14213D&color=FCA311)

| Part | Topic | Apps in this repo |
|---|---|---|
| 0 | Web basics | Diagrams for the new note and single-page app flows |
| 1 | Introduction to React | `courseinfo`, `unicafe`, `anecdotes` |
| 2 | Communicating with the server | `phonebook`, `countries`, `coursecontents` |
| 3 | Programming a server with Node and Express | `phonebook` (backend) |
| 4 | Testing Express servers, user administration | `bloglist` |
| 5 | Testing React apps | `bloglist-frontend` |
| 6 | State management with Redux | `redux-anecdotes`, `unicafe-redux` |
| 7 | React router, custom hooks | `bloglist`, `country-hook`, `routed-anecdotes`, `ultimate-hooks` |

The React apps from parts 1 and 2 use Create React App (`react-scripts` 3.4.1, React 16), and the part 2 apps that call an API use Axios.

## Run an app

```bash
cd part1/unicafe
npm install
npm start
```

The apps use old dependencies, so you may need an older Node version for `react-scripts` 3.4.1.

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
