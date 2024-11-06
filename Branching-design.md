In this diagram we can see how our project will be branched:

<img src="https://github.com/user-attachments/assets/1483f41b-cd2f-4b64-9e58-428cb3259392" alt="Branch diagram" width="600">

We have a **main** branch, from which a **develop** branch is created. From the develop branch, we will create a separate branch for each component of the system version. Each component branch will contain five primary commits, one for each development phase (e.g., Requirements, Analysis, etc.) and, naturally, there may also be intermediate commits.

Each commit must adhere to the timeline outlined in the project schedule.

At the end of each version (alpha and beta), all component branches will be merged back into the develop branch and just after this to the main branch, signifying that the version is fully functional, having completed all stages of development.

# Standarisation

For the sake of clarity and standardisation, we will set criteria for naming and publishing commits:

* All component branches must be named `Component_N` being `N` the number of the component. For example, for the component number 4, its name would be `Component_4`.
* The 5 main commits of each component branch must be named `Component N 'Requirements' Phase`, replacing `N` for the component number and `'Requirements'` for the appropriate phase. For example, for the Design phase in the component number 4, its name would be `Component 4 Design Phase`.

At first we thought about labeling the main commits, indicating its phase on the label. We thought it was a good idea, but after trying it out, we realised that we couldn't repeat names, which would make them too long and add an unnecessary complication that wouldn't really benefit us, so we decided not to use them in the end.