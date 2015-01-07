[Bullet graphs](http://en.wikipedia.org/wiki/Bullet_graph) are an effective and efficient visual representation for key indicators (e.g. KPI), that were proposed by [Stephen Few](http://www.perceptualedge.com/about.php). I find them highly suitable to build dashboards. For this purpose I developed an implementation in R to draw such graphs.

In summary a bullet graph is a variation of a bar graph with additional references that consist of a thick line that represents the reference point (e.g. benchmark, goal, or previous value) and a background that identifies three levels (e.g. Low-Medium-High, Bad-Average-Good, etc.).

The figure below illustrates the main components, though a [complete specification](http://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf) is available on Few’s web site.

![Annotated Bullet Graph example](http://upload.wikimedia.org/wikipedia/en/e/e1/Bullet_graph_labeled.png)

The function `bulletgraph()` provides a simple interface to plot a bullet graph, for instance to reproduce the example above we can use the following statements:

    par(mfrow=c(2,1), mar=c(2,9,.1,1))

    bulletgraph(x=270,ref=260,limits=c(0,200,250,300),
            name= "Revenue 2005 YTD",subname="(U.S. $ in thousands)")

    bulletgraph(x=270,ref=260,limits=c(0,200,250,300),
            name= "Revenue 2005 YTD",subname="(U.S. $ in thousands)",
            col="steelblue4",shades="firebrick")


Will generate the following diagram:

![Example Bullet Graph](/mtorchiano/MTkR/blob/master/images/Bulletgraph.png)

The code can be found in the [Graphs](/mtorchiano/MTkR/tree/master/Graphs) folder.

Note: this page was originally published as a blog post [Bullet Graph in R](https://mtorchiano.wordpress.com/2014/12/20/bullet-graph-an-implementation-in-r/) on my own blog.
