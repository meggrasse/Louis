# Louis

> **⚠️** As Louis's weight has thankfully stabilized, I have no use for the tool and this project is no longer being maintained.
>
> Aside from a couple of exceptions to try with new iOS APIs 🤭

Louis is a software tool to ease the burden of experimental data collection when my cat Louis was losing weight. Its goal is to afford quick and seamless data records, offering a frictionless and convenient method compared to tracking via spreadsheet.

It's built for iOS using Swift and `SwiftUI`. Data is persisted to disk using `SwiftData`.

<img src="./louis.gif" width="500px">

## Next steps

Currently, the app allows for inputting meal data, and viewing and editing past records.

The next features I was planning to add were as follows:

1. **Evaporation Model:** To better capture the dry mass he's consuming. Interestingly, finding a theoretical or empirical model in the literature that fits food dish geometry indoors is non-trivial. I was planning to run an experiment to compare (1) Maxwell-Stefan diffusion and (2) a flat plate advection-diffusion (via the heat-mass transfer analogy) modelling approach (Bergman et al., 2011). 
2. **Body Weight:** Since the end goal is to increase his weight, add form UI and persistence for Louis's weight so it can be compared with meal data. 
3. **Vomit Tracker:** In case gaps in servings are causing him to be sick.
4. **Hydration:** In case I'm able to find an accurate model for evaporation, I could also input the weight of his water bowls to get a sense of how much he's drinking (we'd also need to do this for his fountain, which would need a separate evaporation model). 
5. **Richer Visualizations:** Timeline view of meals, how much he's eaten, and other glanceable information. The idea would afford changing meal conditions on the fly if certain trends are obvious (e.g., he eats more beef than any other flavors) outside of designed experiments.

## References
Bergman, T. L., Lavine, A. S., Incropera, F. P., and DeWitt, D. P. (2011). Fundamentals of Heat and Mass Transfer, 7th ed. Wiley.

## Cat Tax!

<img src="./louis.jpeg" width="500px">