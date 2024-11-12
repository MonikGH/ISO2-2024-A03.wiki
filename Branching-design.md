In this diagram we can see how our project will be branched:

<img src="https://github.com/user-attachments/assets/b39879d9-b9ab-4ae3-8125-5efe1b552773" alt="Branch diagram" width="1000">

We have a **main** branch, from which two more branches will emerge, one for the **client** system and another one for **server** system. In these two branches, the different components will be developed in an independent branch. In these branches is where all commits related to each component will be done.

For each component, we will have 5 main commits corresponding to the development phases (e.g., Requirements, Analysis, etc.). Between these, there could be intermediate commits for patches or minor changes of course. In the diagram each "bubble" represents a primary commit. **Each commit must adhere to the timeline outlined in the project schedule.**
# Standarisation

For the sake of clarity and standardisation, we will set criteria for naming and publishing commits:

* All component branches must be named `Component_N` being `N` the number of the component. For example, for the component number 4, its name would be `Component_4`.
* The 5 main commits of each component branch must be named `Component N 'Requirements' Phase`, replacing `N` for the component number and `'Requirements'` for the appropriate phase. For example, for the Design phase in the component number 4, its name would be `Component 4 Design Phase`.

At first we thought about labeling the main commits, indicating its phase on the label. We thought it was a good idea, but after trying it out, we realised that we couldn't repeat names, which would make them too long and add an unnecessary complication that wouldn't really benefit us, so we decided not to use them in the end.