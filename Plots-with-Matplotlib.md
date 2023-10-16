

# Tips to make figures for scientific papers 
Or how to try  and present your work in a graphically-pleasing way for top journals.

![Slide 1 Image](https://github.com/liphlab/liphlab-wiki/blob/main/material/tips_figures/slide_1_image.png)

## Slide 2

Why you need to think about figures	 Figures are fundamental to convey the  scientific messages  of your paper Figures make it easier for  editors ,  reviewers , and  readers  to understand the main points of your paper High-quality and  clear  figures will most likely increase the interest about your paper Thinking about what you want to show in the figures of your paper will also help  you  to understand how you want your paper to be written, in particular in deciding what goes in the main text, what goes in the supplementary information, and the general flow of the article as well

## Slide 3

General principles Each figure must be as much  self-explained  as possible -  usually people look directly at figures right after reading the abstract, so figures must give a clear-cut idea of your results. Do not overdo it - there is a trade-off between simplicity/cleanliness and quantity of information (this will also help you understand what is  really important  about your results). Especially for top-tier journals, figures must be “inclusive”: as  color-blind  safe as possible, text and labels must be  readable  in-print, etc. Divide et impera.  Keep the code for simulations and the one for analysis/plots as much  independent  as possible.

## Slide 4

Tools (Python + vector graphics)

![Slide 4 Image](slide_4_image.png)

![Slide 4 Image](slide_4_image.png)

![Slide 4 Image](slide_4_image.png)

![Slide 4 Image](slide_4_image.png)

## Slide 5

Matplotlib Matplotlib is the most common Python plotting library. If you know how to use it, it can be  extremely powerful , but requires quite a bit of customization. General tips:   Never ever use default matplotlib colors for your plots! Basically everyone uses matplotlib, so  default  colors will automatically give “low-effort” vibes. There are a lot of tools to choose  color palettes , nice online ones are  https://coolors.co/   and  davidmathlogic.com  ( colorblind ).

![Slide 5 Image](slide_5_image.png)

## Slide 6

Matplotlib Matplotlib is the most common Python plotting library. If you know how to use it, it can be  extremely powerful , but requires quite a bit of customization. General tips:   Tweaking font-sizes and positions of axis labels, ticks, etc, is often fundamental to make a figure  readable  and  clear . Most often than not, the pre-defined sizes and positions will not work nicely.

![Slide 6 Image](slide_6_image.png)

## Slide 7

Matplotlib Matplotlib is the most common Python plotting library. If you know how to use it, it can be  extremely powerful , but requires quite a bit of customization. General tips:   Extra graphical additions (arrows, boxes, etc) can be usually done in matplotlib, but it can be a time-consuming process that can be achieved more easily in Inkscape or any  vector graphics  editor. To do this, you will need to save your plots in .svg format.

![Slide 7 Image](slide_7_image.png)

## Slide 8

Matplotlib Matplotlib is the most common Python plotting library. If you know how to use it, it can be  extremely powerful , but requires quite a bit of customization. General tips:   You can create single panels and then  compose  the figure in Inkscape, or you can directly create  subplots  in matplotlib. A nice graphical tool that helps you do this is pylustrator ( https://github.com/rgerum/pylustrator/tree/master )

![Slide 8 Image](slide_8_image.png)

## Slide 9

Matplotlib Matplotlib is the most common Python plotting library. If you know how to use it, it can be  extremely powerful , but requires quite a bit of customization. General tips:   Many parameters (font, sizes, etc) can be set directly and globally by customizing the  rcParams  dictionary, accessible via  mpl . rcParams [ "key" ]

![Slide 9 Image](slide_9_image.png)

## Slide 10

You can create subplots in many different ways (you can have a look at the documentation). An easy ready-to-use solution is to use  subplot_mosaic , but you can also create more complex grids with  gridspec . But always remember that you can tune the panels’ position in Inkscape or other vector graphic tools later!

![Slide 10 Image](slide_10_image.png)

## Slide 11

As you can see, plotting using the default settings is not particularly good out-of-the-box.  Ticks are inconsistent, same with axes limits Label size is too small Colors are in general flat Legend placement and style is usually a hit-or-miss Fonts can be generally improved

![Slide 11 Image](slide_11_image.png)

## Slide 12

Let’s first try to fix ticks, font sizes, etc. You can choose ticks with the method  ax.set_xticks(iterable)  (and same for the y axis). We can set font sizes and padding globally, but expect needing to tweak particular panels

![Slide 12 Image](slide_12_image.png)

![Slide 12 Image](slide_12_image.png)

## Slide 13

Then, we can change the font family, fix the usage of math fonts, and set the LaTeX integration globally

![Slide 13 Image](slide_13_image.png)

![Slide 13 Image](slide_13_image.png)

## Slide 14

Then, we can fix the legend: font sizes, spacing, size of the lines, etc. We can do this globally or set the parameters for individual legends (this is true in general!)

![Slide 14 Image](slide_14_image.png)

![Slide 14 Image](slide_14_image.png)

## Slide 15

Then, play around with colors (warning: this may take long!). If you have colormaps, there are good ones that are compliant with colorblindness ( https://cmasher.readthedocs.io/index.html )  

![Slide 15 Image](slide_15_image.png)

## Slide 16

You can try different settings (line widths, scatter sizes, borders, etc) and tailor them to the specific figure. Once you are done, save the figure in svg.

![Slide 16 Image](slide_16_image.png)

![Slide 16 Image](slide_16_image.png)

## Slide 17

https://github.com/giorgionicoletti/SciFiguresMPL

![Slide 17 Image](slide_17_image.png)

## Slide 18

Inkscape Inkscape is a powerful open-source tool for  fine-tuning  scientific figures, offering a level of customization that complements programmatically generated plots. One possible workflow is to first generate basic figures in matplotlib, saving them in svg, and then edit them in Inkscape. Many things that may be tricky to do programmatically are easier in vector graphics, like positioning. However, as Inkscape  does not  handle scientific data, it must be used only at the end once you have a very clear idea of what the figure should look like.

![Slide 18 Image](slide_18_image.png)

## Slide 19

Inkscape Importantly, as with all vector graphics - in order to keep the file sizes contained - scatter plots,  contour plots , etc, need to be  rasterized   before they are saved. Otherwise you will be saving millions of lines that can easily crash Inkscape. Once you are satisfied with your figure, you can export it in your preferred format - depending also on the  journal requests  - and be always sure to check the dpi if you are exporting to png or jpg.

![Slide 19 Image](slide_19_image.png)

## Slide 20

Inkscape

![Slide 20 Image](slide_20_image.png)

![Slide 20 Image](slide_20_image.png)

## Slide 21

Inkscape

![Slide 21 Image](slide_21_image.png)

![Slide 21 Image](slide_21_image.png)

## Slide 22



![Slide 22 Image](slide_22_image.png)

## Slide 23

Seaborn Seaborn is another common  Python plotting library, which has Matplotlib at its core. It’s  extremely powerful  for  data visualization  and  statistical analysis .   It is well integrated with Pandas

![Slide 23 Image](slide_23_image.png)

![Slide 23 Image](slide_23_image.png)

![Slide 23 Image](slide_23_image.png)

## Slide 24

Seaborn Seaborn is another common Python plotting library, which has Matplotlib at its core. It’s  extremely powerful  for  data visualization  and  statistical analysis .   Good results with small effort

![Slide 24 Image](slide_24_image.png)

![Slide 24 Image](slide_24_image.png)

![Slide 24 Image](slide_24_image.png)

## Slide 25

Seaborn Seaborn is another common Python plotting library, which has Matplotlib at its core. It’s  extremely powerful  for  data visualization  and  statistical analysis .   Highly personalizable

![Slide 25 Image](slide_25_image.png)

![Slide 25 Image](slide_25_image.png)

![Slide 25 Image](slide_25_image.png)

## Slide 26

Seaborn Seaborn is another common Python plotting library, which has Matplotlib at its core. It’s  extremely powerful  for  data visualization  and  statistical analysis .   Figsize is important!

![Slide 26 Image](slide_26_image.png)

![Slide 26 Image](slide_26_image.png)

![Slide 26 Image](slide_26_image.png)

![Slide 26 Image](slide_26_image.png)

## Slide 27

Biorender It provides a specialized platform for creating high-quality  biological  illustrations.  You can log in with SSO. Useful for schemes. Highly  personalizable. >1000  of pre-made icons.

![Slide 27 Image](slide_27_image.png)

![Slide 27 Image](slide_27_image.png)

## Slide 28

Examples

![Slide 28 Image](slide_28_image.png)

![Slide 28 Image](slide_28_image.png)

## Slide 29

Examples Define your own log-binning function and avoid histograms

![Slide 29 Image](slide_29_image.png)

![Slide 29 Image](slide_29_image.png)

## Slide 30

Examples

![Slide 30 Image](slide_30_image.png)

## Slide 31

Examples

![Slide 31 Image](slide_31_image.png)

## Slide 32

Take-home message Making nice figures  is not  wasting time Explore these and also other tools Find your own style ChatGPT is great for learning
