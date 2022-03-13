I chose a View Container Design Pattern for this project as it is a small scale project and it works perfectly fine. The whole architecture can be viewed on this [link](https://app.terrastruct.com/diagrams/1310026971).

It has list of `pages`, `components` & `interfaces`. The pages are further subdivided into four categories i.e. `Apollo`, `Container`, `Queries` & `View`. All the global components can be rendered inside `View` stateless component. `Container` component is the stateful component and handles the logic of the page. `Apollo` component uses `GraphQL` queries from `Queries` to interact with the cloud.

![architecture](https://github.com/zafar-saleem/xlaunches/raw/master/screenshots/Architecture.png)