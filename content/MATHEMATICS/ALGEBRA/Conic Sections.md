[[Conic Sections]] are shapes made from the intersection of a plane and a cone. It is a part of Pre-[[Calculus]], [[Algebra]], and Analytic [[Geometry]].
The general form of conic sections:

$$
Ax^{2}+Bxy+Cy^{2}+Dx+Ey+F=0
$$

Where:
${}A,B,{}$ or ${}C{}$ are not all ${}0{}$

# Circle

See also:

The standard form/center-radius form:

$$
(x-h)^{2}+(y-k)^{2}=r^{2}
$$

Its general form is:

$$
Ax^{2}+Cy^{2}+Dx+Ey+F=0
$$

Its graph will look like:

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]

\draw[step=1,black!50,thin](-8,-8)grid(8,8);
\draw[Latex-Latex,line width=1pt](-8,0)--(8,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-8)--(0,8)node[right]{$y$};

\foreach \x in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[left,font=\small] at (0,\y){$\y$};

\draw[green,line width=1pt] (0,0) circle (2);
\draw[blue, line width=1pt] (4,-3) circle (3);

\node[circle,fill=red,inner sep=1.5pt,label={above right:$(0,0)$}] at (0,0){};

\node[circle,fill=red,inner sep=1.5pt,label={above right:$(4,-3)$}] at (4,-3){};

\end{tikzpicture}
\end{document}
```

# Parabola

A parabola is the set of all points in a plane where the distance of the points to a fixed point and fixed line are equal.
The standard form:

$$
(y-k)^{2}=4a(x-h)\\
(x-h)^{2}=4a(y-k)
$$

The general form:

$$
Ax^{2}+Dx+Ey+F=0\\
Cy^{2}+Dx+Ey+F=0
$$

Parts of a Parabola:

| Orientation |     Focus      |  Directrix   | Axis of Symmetry | End Points of Latus Rectum |
| :---------- | :------------: | :----------: | :--------------: | :------------------------: |
| Vertical    | ${}(h,k+ a){}$ | ${}y=k- a{}$ |    ${}x=h{}$     |    ${}(h\pm 2a,k+a){}$     |
| Horizontal  | ${}(h+ a,k){}$ | ${}x=h-a{}$  |    ${}y=k{}$     |    ${}(h+a,k\pm 2a){}$     |

${}|a|={}$focal length or focal distance
Vertex${}=P(h,k){}$
Length of Latus Rectum${}=4|a|{}$

Its graph will look like this:

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]

\draw[step=1,black!50,thin](-8,-8)grid(8,8);
\draw[Latex-Latex,line width=1pt](-8,0)--(8,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-8)--(0,8)node[right]{$y$};

\foreach \x in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[left,font=\small] at (0,\y){$\y$};

\begin{scope}
\clip(-8,-8) rectangle (8,8);
\draw[green,line width=1pt,smooth,samples=100,domain=-8:8] plot ({\x},{0.25*(\x)^2}); 
\end{scope}
\node[circle,fill=red,inner sep=1.5pt,label={below right:$(0,0)$}] at (0,0){};
\draw[red,line width=1pt,dashed](-8,-1)--(8,-1);
\node[circle,fill=red,inner sep=1.5pt,label={above right:$(0,1)$}] at (0,1){};
\node[circle,fill=red,inner sep=1.5pt,label={right:$(2,1)$}] at (2,1){};
\node[circle,fill=red,inner sep=1.5pt,label={left:$(-2,1)$}] at (-2,1){};
\draw[blue,line width=1pt,dashed](0,-8)--(0,8);
\draw[teal,line width=1pt,dashed](-2,1)--(2,1);

\end{tikzpicture}
\end{document}
```

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]

\draw[step=1,black!50,thin](-8,-8)grid(8,8);
\draw[Latex-Latex,line width=1pt](-8,0)--(8,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-8)--(0,8)node[right]{$y$};

\foreach \x in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[left,font=\small] at (0,\y){$\y$};

\begin{scope}
\clip (-8,-8) rectangle (8,8);
\draw[green,line width=1pt,smooth,samples=100,domain=-8:8] plot ({\x},{0.5*(\x-2)^2 +1}); 
\end{scope}

\node[circle,fill=red,inner sep=1.5pt,label={below right:$(2,1)$}] at (2,1){};
\draw[red,line width=1pt,dashed](-8,0.5)--(8,0.5);
\node[circle,fill=red,inner sep=1.5pt,label={above right:$(2,\frac{3}{2})$}] at (2,1.5){};
\node[circle,fill=red,inner sep=1.5pt,label={right:$(3,\frac{3}{2})$}] at (3,1.5){};
\node[circle,fill=red,inner sep=1.5pt,label={left:$(1,\frac{3}{2})$}] at (1,1.5){};
\draw[blue,line width=1pt,dashed](2,-8)--(2,8);
\draw[teal,line width=1pt,dashed](1,1.5)--(3,1.5);

\end{tikzpicture}
\end{document}
```

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]

\draw[step=1,black!50,thin](-8,-8)grid(8,8);
\draw[Latex-Latex,line width=1pt](-8,0)--(8,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-8)--(0,8)node[right]{$y$};

\foreach \x in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[left,font=\small] at (0,\y){$\y$};

\begin{scope}
\clip (-8,-8) rectangle (8,8);
\draw[green,line width=1pt,smooth,samples=100,domain=-8:8] plot ({\x},{-0.4*(\x+4)^2 +3}); 
\end{scope}

\node[circle,fill=red,inner sep=1.5pt,label={above right:$(-4,3)$}] at (-4,3){};
\draw[red,line width=1pt,dashed](-8,3.625)--(8,3.625);
\node[circle,fill=red,inner sep=1.5pt,label={below right:$(-4,\frac{19}{8})$}] at (-4,2.375){};
\node[circle,fill=red,inner sep=1.5pt,label={left:$(\frac{21}{4},\frac{19}{8})$}] at (-5.25,2.375){};
\node[circle,fill=red,inner sep=1.5pt,label={right:$(\frac{11}{4},\frac{19}{8})$}] at (-2.75,2.375){};
\draw[blue,line width=1pt,dashed](-4,-8)--(-4,8);
\draw[teal,line width=1pt,dashed](-5.25,2.375)--(-2.75,2.375);

\end{tikzpicture}
\end{document}
```

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]

\draw[step=1,black!50,thin](-8,-8)grid(8,8);
\draw[Latex-Latex,line width=1pt](-8,0)--(8,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-8)--(0,8)node[right]{$y$};

\foreach \x in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[left,font=\small] at (0,\y){$\y$};

\begin{scope}
\clip (-8,-8) rectangle (8,8);
\draw[green,line width=1pt,smooth,samples=100,domain=-8:8,variable=\y] plot ({0.125*(\y-2)^2 -1},{\y}); 
\end{scope}

\node[circle,fill=red,inner sep=1.5pt,label={below left:$(-1,2)$}] at (-1,2){};
\draw[red,line width=1pt,dashed](-3,-8)--(-3,8);
\node[circle,fill=red,inner sep=1.5pt,label={below right:$(1,2)$}] at (1,2){};
\node[circle,fill=red,inner sep=1.5pt,label={right:$(1,6)$}] at (1,6){};
\node[circle,fill=red,inner sep=1.5pt,label={right:$(1,-2)$}] at (1,-2){};
\draw[blue,line width=1pt,dashed](8,2)--(-8,2);
\draw[teal,line width=1pt,dashed](1,6)--(1,-2);

\end{tikzpicture}
\end{document}
```

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]

\draw[step=1,black!50,thin](-10,-10)grid(10,10);
\draw[Latex-Latex,line width=1pt](-10,0)--(10,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-10)--(0,10)node[right]{$y$};

\foreach \x in {-10,-9,-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8,9,10} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-10,-9,-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8,9,10} \node[left,font=\small] at (0,\y){$\y$};

\begin{scope}
\clip (-10,-10) rectangle (10,10);
\draw[green,line width=1pt,smooth,samples=100,domain=-10:10,variable=\y] plot ({-0.08333*(\y+2)^2 +4},{\y}); 
\end{scope}

\node[circle,fill=red,inner sep=1.5pt,label={below right:$(4,-2)$}] at (4,-2){};
\draw[red,line width=1pt,dashed](7,-10)--(7,10);
\node[circle,fill=red,inner sep=1.5pt,label={below right:$(1,-2)$}] at (1,-2){};
\node[circle,fill=red,inner sep=1.5pt,label={right:$(1,4)$}] at (1,4){};
\node[circle,fill=red,inner sep=1.5pt,label={right:$(1,-8)$}] at (1,-8){};
\draw[blue,line width=1pt,dashed](10,-2)--(-10,-2);
\draw[teal,line width=1pt,dashed](1,4)--(1,-8);

\end{tikzpicture}
\end{document}
```

# Ellipse

An ellipse is the set of all points in a plane where the distance of said points are equal to the sum to its distance from two fixed points.
The standard form:

$$
\frac{(x-h)^{2}}{a^{2}}+\frac{(y-k)^{2}}{b^{2}}=1\\
\frac{(x-h)^{2}}{b^{2}}+\frac{(y-k)^{2}}{a^{2}}=1
$$

The general form:

$$
Ax^{2}+Cy^{2}+Dx+Ey+F=0
$$

Parts of an Ellipse:

| Orientation |     Vertices     |    Covertices    |       Foci       |            Endpoints of Latera Recta             |
| ----------- | :--------------: | :--------------: | :--------------: | :----------------------------------------------: |
| Horizontal  | ${}(h\pm a,k){}$ | ${}(h,k\pm b){}$ | ${}(h\pm c,k){}$ | ${}\left( h\pm c,k\pm \frac{b^{2}}{a} \right){}$ |
| Vertical    | ${}(h,k\pm a){}$ | ${}(h,k\pm b){}$ | ${}(h,k\pm c){}$ | ${}\left( h\pm \frac{b^{2}}{a},k\pm c \right){}$ |

Length of Latera Recta${}=\frac{2b^{2}}{a}{}$
Length of Major Axis${}=2a{}$
Length of Minor Axis${}=2b{}$
Length of Foci${}=2c{}$

Where:
${}c^{2}=a^{2}-b^{2}{}$
The major axis is the line segment connecting the vertices
The minor axis is the line segment connecting the co-vertices

Its graph will look like this:

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]

\draw[step=1,black!50,thin](-8,-8)grid(8,8);
\draw[Latex-Latex,line width=1pt](-8,0)--(8,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-8)--(0,8)node[right]{$y$};

\foreach \x in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[left,font=\small] at (0,\y){$\y$};

\draw[green,line width=1pt,smooth] (0,0) ellipse (4 and 3); 

\node[circle,fill=red,inner sep=1.5pt,label={below left:$(0,0)$}] (center) at (0,0){};

\node[circle,fill=red,inner sep=1.5pt,label={above left:$(-4,0)$}] (a1) at (-4,0){};
\node[circle,fill=red,inner sep=1.5pt,label={above right:$(4,0)$}] (a2) at (4,0){};

\node[circle,fill=blue,inner sep=1.5pt,label={below left:$(0,-3)$}] (b1) at (0,-3){};
\node[circle,fill=blue,inner sep=1.5pt,label={above right:$(0,3)$}] (b2) at (0,3){};

\node[circle,fill=teal,inner sep=1.5pt,label={below right:$(\sqrt{7},0)$}] (f1) at (2.6458,0){};
\node[circle,fill=teal,inner sep=1.5pt,label={below left:$(-\sqrt{7},0)$}] (f2) at (-2.6458,0){};

\node[circle,fill=teal,inner sep=1.5pt,label={above right:$(\sqrt{7},\frac{9}{4})$}] (l1) at (2.6458,2.25){};
\node[circle,fill=teal,inner sep=1.5pt,label={below right:$(\sqrt{7},-\frac{9}{4})$}] (r1) at (2.6458,-2.25){};
\node[circle,fill=teal,inner sep=1.5pt,label={above left:$(-\sqrt{7},\frac{9}{4})$}] (l2) at (-2.6458,2.25){};
\node[circle,fill=teal,inner sep=1.5pt,label={below left:$(-\sqrt{7},-\frac{9}{4})$}] (r2) at (-2.6458,-2.25){};

\draw[red,line width=1pt,dashed](a1)--(a2);
\draw[blue,line width=1pt,dashed](b1)--(b2);
\draw[teal,line width=1pt,dashed](l1)--(r1);
\draw[teal,line width=1pt,dashed](l2)--(r2);

\end{tikzpicture}
\end{document}
```

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]

\draw[step=1,black!50,thin](-8,-8)grid(8,8);
\draw[Latex-Latex,line width=1pt](-8,0)--(8,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-8)--(0,8)node[right]{$y$};

\foreach \x in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[left,font=\small] at (0,\y){$\y$};

\draw[green,line width=1pt,smooth] (2,-1) ellipse (3 and 5); 

\node[circle,fill=red,inner sep=1.5pt,label={below left:$(2,-1)$}] (center) at (2,-1){};

\node[circle,fill=red,inner sep=1.5pt,label={above left:$(2,4)$}] (a1) at (2,4){};
\node[circle,fill=red,inner sep=1.5pt,label={below right:$(2,-6)$}] (a2) at (2,-6){};

\node[circle,fill=blue,inner sep=1.5pt,label={below right:$(5,-1)$}] (b1) at (5,-1){};
\node[circle,fill=blue,inner sep=1.5pt,label={below left:$(-1,-1)$}] (b2) at (-1,-1){};

\node[circle,fill=teal,inner sep=1.5pt,label={above right:$(2,-5)$}] (f1) at (2,-5){};
\node[circle,fill=teal,inner sep=1.5pt,label={below left:$(2,3)$}] (f2) at (2,3){};

\node[circle,fill=teal,inner sep=1.5pt,label={above right:$(\frac{19}{5},3)$}] (l1) at (3.8,3){};
\node[circle,fill=teal,inner sep=1.5pt,label={above left:$(\frac{1}{5},3)$}] (r1) at (0.2,3){};
\node[circle,fill=teal,inner sep=1.5pt,label={below right:$(\frac{19}{5},-5)$}] (l2) at (3.8,-5){};
\node[circle,fill=teal,inner sep=1.5pt,label={below left:$(\frac{1}{5},-5)$}] (r2) at (0.2,-5){};

\draw[red,line width=1pt,dashed](a1)--(a2);
\draw[blue,line width=1pt,dashed](b1)--(b2);
\draw[teal,line width=1pt,dashed](l1)--(r1);
\draw[teal,line width=1pt,dashed](l2)--(r2);

\end{tikzpicture}
\end{document}
```

# Hyperbola

The standard form:

$$
\frac{(x-h)^{2}}{a^{2}}-\frac{(y-k)^{2}}{b^{2}}=1\\
\frac{(y-k)^{2}}{a^{2}}-\frac{(x-h)^{2}}{b^{2}}=1
$$

The general form:

$$
Ax^{2}+Cy^{2}+Dx+Ey+F=0
$$

Parts of an Hyperbola:

| Orientation |     Vertices     |    Covertices    |       Foci       |            Endpoints of Latera Recta             |           Asymptotes           |
| ----------- | :--------------: | :--------------: | :--------------: | :----------------------------------------------: | :----------------------------: |
| Horizontal  | ${}(h\pm a,k){}$ | ${}(h,k\pm b){}$ | ${}(h\pm c,k){}$ | ${}\left( h\pm c,k\pm \frac{b^{2}}{a} \right){}$ | ${}y-k=\pm \frac{b}{a}(x-h){}$ |
| Vertical    | ${}(h,k\pm a){}$ | ${}(h,k\pm b){}$ | ${}(h,k\pm c){}$ | ${}\left( h\pm \frac{b^{2}}{a},k\pm c \right){}$ | ${}y-k=\pm \frac{a}{b}(x-h){}$ |

Length of Latera Recta${}=\frac{2b^{2}}{a}{}$
Length of Transverse Axis${}=2a{}$
Length of Conjugate Axis${}=2b{}$
Length of Foci${}=2c{}$

Where:
${}c^{2}=a^{2}+b^{2}{}$

Its graph will look like this:

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]

\draw[step=1,black!50,thin](-8,-8)grid(8,8);
\draw[Latex-Latex,line width=1pt](-8,0)--(8,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-8)--(0,8)node[right]{$y$};

\foreach \x in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[left,font=\small] at (0,\y){$\y$};

\begin{scope}
\clip(-8,-8) rectangle (8,8);
\draw[green,line width=1pt,smooth,samples=100,domain=-8:8,variable=\y] plot ({sqrt(\y*\y +1)},\y); 
\draw[green,line width=1pt,smooth,samples=100,domain=-8:8,variable=\y] plot ({-sqrt(\y*\y +1)},\y); 
\end{scope}

\node[circle,fill=red,inner sep=1.5pt,label={below left:$(0,0)$}] (center) at (0,0){};

\node[circle,fill=red,inner sep=1.5pt,label={above left:$(-1,0)$}] (a1) at (-1,0){};
\node[circle,fill=red,inner sep=1.5pt,label={above right:$(1,0)$}] (a2) at (1,0){};

\node[circle,fill=blue,inner sep=1.5pt,label={above left:$(0,1)$}] (b1) at (0,1){};
\node[circle,fill=blue,inner sep=1.5pt,label={below right:$(0,-1)$}] (b2) at (0,-1){};

\node[circle,fill=teal,inner sep=1.5pt,label={below left:$(-\sqrt{2},0)$}] (f1) at (-1.4142,0){};
\node[circle,fill=teal,inner sep=1.5pt,label={below right:$(\sqrt{2},0)$}] (f2) at (1.4142,0){};

\node[circle,fill=teal,inner sep=1.5pt,label={above left:$(-\sqrt{2},1)$}] (l1) at (-1.4142,1){};
\node[circle,fill=teal,inner sep=1.5pt,label={below left:$(-\sqrt{2},-1)$}] (r1) at (-1.4142,-1){};
\node[circle,fill=teal,inner sep=1.5pt,label={above right:$(\sqrt{2},1)$}] (l2) at (1.4142,1){};
\node[circle,fill=teal,inner sep=1.5pt,label={below right:$(\sqrt{2},-1)$}] (r2) at (1.4142,-1){};

\draw[red,line width=1pt,dashed](a1)--(a2);
\draw[blue,line width=1pt,dashed](b1)--(b2);
\draw[teal,line width=1pt,dashed](l1)--(r1);
\draw[teal,line width=1pt,dashed](l2)--(r2);
\draw[violet,line width=1pt,dashed](a1)-- ++(0,1);
\draw[violet,line width=1pt,dashed](a1)-- ++(0,-1);
\draw[violet,line width=1pt,dashed](a2)-- ++(0,1);
\draw[violet,line width=1pt,dashed](a2)-- ++(0,-1);
\draw[violet,line width=1pt,dashed](b1)-- ++(1,0);
\draw[violet,line width=1pt,dashed](b1)-- ++(-1,0);
\draw[violet,line width=1pt,dashed](b2)-- ++(1,0);
\draw[violet,line width=1pt,dashed](b2)-- ++(-1,0);
\begin{scope}
\clip(-8,-8) rectangle (8,8);
\draw[violet,line width=1pt,smooth,samples=100,domain=-8:8,dashed] plot (\x,\x); 
\draw[violet,line width=1pt,smooth,samples=100,domain=-8:8,dashed] plot (\x,-\x); 
\end{scope}

\end{tikzpicture}
\end{document}
```

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]
\pgfmathsetmacro{\a}{3};
\pgfmathsetmacro{\b}{4};
\draw[step=1,black!50,thin](-8,-8)grid(8,8);
\draw[Latex-Latex,line width=1pt](-8,0)--(8,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-8)--(0,8)node[right]{$y$};

\foreach \x in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[left,font=\small] at (0,\y){$\y$};

\begin{scope}
\clip(-8,-8) rectangle (8,8);
\draw[green,line width=1pt,smooth,samples=100,domain=-8:8,variable=\y] plot ({sqrt(((9)/(16))*(\y-2)*(\y-2) +9)+1},\y); 
\draw[green,line width=1pt,smooth,samples=100,domain=-8:8,variable=\y] plot ({-sqrt(((9)/(16))*(\y-2)*(\y-2) +9)+1},\y); 
\end{scope}

\node[circle,fill=red,inner sep=1.5pt,label={below left:$(1,2)$}] (center) at (1,2){};

\node[circle,fill=red,inner sep=1.5pt,label={above left:$(-2,2)$}] (a1) at (-2,2){};
\node[circle,fill=red,inner sep=1.5pt,label={above right:$(4,2)$}] (a2) at (4,2){};

\node[circle,fill=blue,inner sep=1.5pt,label={above left:$(1,6)$}] (b1) at (1,6){};
\node[circle,fill=blue,inner sep=1.5pt,label={below right:$(1,-2)$}] (b2) at (1,-2){};

\node[circle,fill=teal,inner sep=1.5pt,label={below left:$(-4,2)$}] (f1) at (-4,2){};
\node[circle,fill=teal,inner sep=1.5pt,label={below right:$(6,2)$}] (f2) at (6,2){};

\node[circle,fill=teal,inner sep=1.5pt,label={above left:$(-4,\frac{22}{3})$}] (l1) at (-4,7.33){};
\node[circle,fill=teal,inner sep=1.5pt,label={below left:$(-4,-\frac{10}{3})$}] (r1) at (-4,-3.33){};
\node[circle,fill=teal,inner sep=1.5pt,label={above right:$(6,\frac{22}{3})$}] (l2) at (6,7.33){};
\node[circle,fill=teal,inner sep=1.5pt,label={below right:$(6,-\frac{10}{3})$}] (r2) at (6,-3.33){};

\draw[red,line width=1pt,dashed](a1)--(a2);
\draw[blue,line width=1pt,dashed](b1)--(b2);
\draw[teal,line width=1pt,dashed](l1)--(r1);
\draw[teal,line width=1pt,dashed](l2)--(r2);
\draw[violet,line width=1pt,dashed](a1)-- ++(0,\b);
\draw[violet,line width=1pt,dashed](a1)-- ++(0,-\b);
\draw[violet,line width=1pt,dashed](a2)-- ++(0,\b);
\draw[violet,line width=1pt,dashed](a2)-- ++(0,-\b);
\draw[violet,line width=1pt,dashed](b1)-- ++(\a,0);
\draw[violet,line width=1pt,dashed](b1)-- ++(-\a,0);
\draw[violet,line width=1pt,dashed](b2)-- ++(\a,0);
\draw[violet,line width=1pt,dashed](b2)-- ++(-\a,0);
\begin{scope}
\clip(-8,-8) rectangle (8,8);
\draw[violet,line width=1pt,smooth,samples=100,domain=-8:8,dashed] plot (\x,{(4/3)*\x+(2/3)}); 
\draw[violet,line width=1pt,smooth,samples=100,domain=-8:8,dashed] plot (\x,{(-4/3)*\x+(10/3)}); 
\end{scope}

\end{tikzpicture}
\end{document}
```

```tikz
\usetikzlibrary{calc,arrows.meta}

\begin{document}
\begin{tikzpicture}[scale=0.75]
\pgfmathsetmacro{\a}{2};
\pgfmathsetmacro{\b}{1};
\draw[step=1,black!50,thin](-8,-8)grid(8,8);
\draw[Latex-Latex,line width=1pt](-8,0)--(8,0)node[above]{$x$};
\draw[Latex-Latex,line width=1pt](0,-8)--(0,8)node[right]{$y$};

\foreach \x in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[below,font=\small] at (\x,0){$\x$};

\foreach \y in {-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8} \node[left,font=\small] at (0,\y){$\y$};

\begin{scope}
\clip(-8,-8) rectangle (8,8);
\draw[green,line width=1pt,smooth,samples=100,domain=-8:8] plot (\x,{sqrt(((4)/(1))*(\x+2)*(\x+2) +4)-1}); 
\draw[green,line width=1pt,smooth,samples=100,domain=-8:8] plot (\x,{-sqrt(((4)/(1))*(\x+2)*(\x+2) +4)-1}); 
\end{scope}

\node[circle,fill=red,inner sep=1.5pt,label={below:$(-2,-1)$}] (center) at (-2,-1){};

\node[circle,fill=red,inner sep=1.5pt,label={above right:$(-2,1)$}] (a1) at (-2,1){};
\node[circle,fill=red,inner sep=1.5pt,label={above left:$(-2,-3)$}] (a2) at (-2,-3){};

\node[circle,fill=blue,inner sep=1.5pt,label={right:$(-1,-1)$}] (b1) at (-1,-1){};
\node[circle,fill=blue,inner sep=1.5pt,label={left:$(-3,-1)$}] (b2) at (-3,-1){};

\node[circle,fill=teal,inner sep=1.5pt,label={above left:$(-2,-1+\sqrt{5})$}] (f1) at (-2,1.2361){};
\node[circle,fill=teal,inner sep=1.5pt,label={below right:$(-2,-1-\sqrt{5})$}] (f2) at (-2,-3.2361){};

\node[circle,fill=teal,inner sep=1.5pt,label={above right:$(-\frac{3}{2},-1+\sqrt{5})$}] (l1) at (-1.5,1.23608){};
\node[circle,fill=teal,inner sep=1.5pt,label={below left:$(-\frac{5}{2},-1+\sqrt{5})$}] (r1) at (-2.5,1.23608){};
\node[circle,fill=teal,inner sep=1.5pt,label={above right:$(-\frac{3}{2},-1-\sqrt{5})$}] (l2) at (-1.5,-3.2361){};
\node[circle,fill=teal,inner sep=1.5pt,label={below left:$(-\frac{5}{2},-1-\sqrt{5})$}] (r2) at (-2.5,-3.2361){};

\draw[red,line width=1pt,dashed](a1)--(a2);
\draw[blue,line width=1pt,dashed](b1)--(b2);
\draw[teal,line width=1pt,dashed](l1)--(r1);
\draw[teal,line width=1pt,dashed](l2)--(r2);
\draw[violet,line width=1pt,dashed](a1)-- ++(\b,0);
\draw[violet,line width=1pt,dashed](a1)-- ++(-\b,0);
\draw[violet,line width=1pt,dashed](a2)-- ++(\b,0);
\draw[violet,line width=1pt,dashed](a2)-- ++(-\b,0);
\draw[violet,line width=1pt,dashed](b1)-- ++(0,\a);
\draw[violet,line width=1pt,dashed](b1)-- ++(0,-\a);
\draw[violet,line width=1pt,dashed](b2)-- ++(0,\a);
\draw[violet,line width=1pt,dashed](b2)-- ++(0,-\a);
\begin{scope}
\clip(-8,-8) rectangle (8,8);
\draw[violet,line width=1pt,smooth,samples=100,domain=-8:8,dashed] plot (\x,{2*\x+3}); 
\draw[violet,line width=1pt,smooth,samples=100,domain=-8:8,dashed] plot (\x,{-2*\x-5}); 
\end{scope}

\end{tikzpicture}
\end{document}
```
