![Slide 1 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_5_image.png)

# Tips to make figures for scientific papers with Matplotlib
### Or how to try  and present your work in a graphically-pleasing way for top journals.

Figures are fundamental to convey the scientific messages of your paper.
* Figures make it easier for editors, reviewers, and readers to understand the main points of your paper
* High-quality and  clear  figures will most likely increase the interest about your paper
* Thinking about what you want to show in the figures of your paper will also help  you  to understand how you want your paper to be written, in particular in deciding what goes in the main text, what goes in the supplementary information, and the general flow of the article as well.

## General principles
* Each figure must be as much self-explained as possible--usually people look directly at figures right after reading the abstract, so figures must give a clear-cut idea of your results. 
* Do not overdo it--there is a trade-off between simplicity/cleanliness and quantity of information (this will also help you understand what is  really important  about your results). 
* Especially for top-tier journals, figures must be “inclusive”: as  color-blind  safe as possible, text and labels must be  readable  in-print, etc. Divide et impera.  Keep the code for simulations and the one for analysis/plots as much  independent  as possible.

## Matplotlib 
Matplotlib is the most common Python plotting library. If you know how to use it, it can be  extremely powerful , but requires quite a bit of customization. 
General tips: 
* Never ever use default matplotlib colors for your plots! Basically everyone uses matplotlib, so  default  colors will automatically give “low-effort” vibes. There are a lot of tools to choose  color palettes , nice online ones are [coolors.com](https://coolors.co/) and  [davidmathlogic.com](davidmathlogic.com) for colorblind palettes.
* Tweaking font-sizes and positions of axis labels, ticks, etc, is often fundamental to make a figure  readable  and  clear . Most often than not, the pre-defined sizes and positions will not work nicely.
* Extra graphical additions (arrows, boxes, etc) can be usually done in matplotlib, but it can be a time-consuming process that can be achieved more easily in Inkscape or any  vector graphics  editor. To do this, you will need to save your plots in .svg format.
* You can create single panels and then  compose  the figure in Inkscape, or you can directly create  subplots  in matplotlib. A nice graphical tool that helps you do this is pylustrator ( https://github.com/rgerum/pylustrator/tree/master )
* Many parameters (font, sizes, etc) can be set directly and globally by customizing the  rcParams  dictionary, accessible via 
`mpl.rcParams["key"]`

You can create subplots in many different ways (you can have a look at the documentation). An easy ready-to-use solution is to use  subplot_mosaic , but you can also create more complex grids with  gridspec . But always remember that you can tune the panels’ position in Inkscape or other vector graphic tools later!

![Slide 10 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_10_image.png)

As you can see, plotting using the default settings is not particularly good out-of-the-box. 
* Ticks are inconsistent, same with axes limits 
* Label size is too small 
* Colors are in general flat Legend placement and style is usually a hit-or-miss 
* Fonts can be generally improved

![Slide 11 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_11_image.png)

Let’s first try to fix ticks, font sizes, etc. You can choose ticks with the method  ax.set_xticks(iterable)  (and same for the y axis). We can set font sizes and padding globally, but expect needing to tweak particular panels

![Slide 12 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_12_image.png)

![Slide 12 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_12_image.png)

Then, we can change the font family, fix the usage of math fonts, and set the LaTeX integration globally.

![Slide 13 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_13_image.png)

![Slide 13 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_13_image.png)

Then, we can fix the legend: font sizes, spacing, size of the lines, etc. We can do this globally or set the parameters for individual legends (this is true in general!)

![Slide 14 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_14_image.png)

![Slide 14 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_14_image.png)

## Slide 15

Then, play around with colors (warning: this may take long!). If you have colormaps, there are good ones that are compliant with [colorblindness](https://cmasher.readthedocs.io/index.html)  

![Slide 15 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_15_image.png)

You can try different settings (line widths, scatter sizes, borders, etc) and tailor them to the specific figure. Once you are done, save the figure in svg.

![Slide 16 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_16_image.png)

![Slide 16 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_16_image.png)