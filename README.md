![Ahmed Elhussieny — Test automation, API testing and AI-assisted QA](./banner.svg)

I build automated tests with **Playwright and TypeScript**. I like to follow a user action from the browser to the API and back, especially when the two tell different stories.

### How I test

Take a booking request that times out. The user clicks *Retry*. Did the first request succeed? Did the second one create a duplicate?

| Layer | What I check |
| :--- | :--- |
| **Browser** · Playwright | Can the user recover from the timeout and see the correct booking status? |
| **API** · Postman | Do repeated requests leave exactly one booking on the server? |
| **Regression** · TypeScript | Can the test reproduce the failure and show which request caused it? |

### What I’m working on

I’m exploring how AI can turn requirements into draft test cases. I review the expected results, check them against the application, and automate the scenarios worth running on every release.

### Coding foundations

[**C programming**](https://github.com/hussieny/alx-low_level_programming) · [**Shell and DevOps**](https://github.com/hussieny/alx-system_engineering-devops)
