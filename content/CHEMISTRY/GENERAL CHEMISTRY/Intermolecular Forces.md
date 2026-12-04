Intermolecular forces (not to be confused with [[Chemical Bonding#Ionic Bonds|Intermolecular Forces]]) are the forces acting between molecules (usually of the same nature). This is usually taught as part of [[General Chemistry]].

# Molecular Polarity

Molecules become **polar** or have a _partial_ positive (${}\delta^{+}{}$) and _partial_ negative (${}\delta^{-}{}$) side when the molecule experiences a **net dipole moment**.
Net dipole moments exist due to the **electronegativity** difference of the atoms in the molecule. Where the shared electrons are closer to the more electronegative atom than to the less electronegative atom but not far enough to ionize the other atom. Dipole moments are considered and treated as [[Vectors|vectors]]. Electronegativity difference or dipole moment on  molecules can be represented in two ways:
By Cross Arrows:

```tikz
\usepackage{amsmath}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}
\draw (-0.6,0)--(0.6,0);
\node[font=\fontsize{14}{14}] at (-1,0){$\mathrm{H}$};
\node[font=\fontsize{14}{14}] at (1,0){$\mathrm{Cl}$};
\draw[|-Latex, line width=1pt](-0.75,0.5)--(0.75,0.5);
\end{tikzpicture}
\end{document}
```

and/or by partial charge notation

```tikz
\usepackage{amsmath}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}
\draw (-0.6,0)--(0.6,0);
\node[font=\fontsize{14}{14}] at (-1,0){$\mathrm{H}$};
\node[font=\fontsize{14}{14}] at (1,0){$\mathrm{Cl}$};
\node at (-1.25,0.25){$\delta^{+}$};
\node at (1.45,0.25){$\delta^{-}$};
\end{tikzpicture}
\end{document}
```

Usually, cross arrows are recommended to easily get the net dipole moment.

When the molecules does not experience a net dipole moment, they are considered a non-polar molecule.
When a molecule does not experience a net dipole moment, the dipole moments either cancelled each other by geometrical symmetry and/or equal electronegativity (the electronegativity difference is ${}0{}$)

This is a non-polar molecule:
(Methane, ${}\ce{CH4}{}$)

```tikz
\usepackage{amsmath}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}
\node[font=\fontsize{14}{14}](C) at (0,0){$\mathrm{O}$};
\node[font=\fontsize{14}{14}](H1) at (0,2){$\mathrm{H}$};
\node[font=\fontsize{14}{14}](H2) at (0,-2){$\mathrm{H}$};
\node[font=\fontsize{14}{14}](H3) at (2,0){$\mathrm{H}$};
\node[font=\fontsize{14}{14}](H4) at (-2,0){$\mathrm{H}$};
\draw (C)--(H1);
\draw (C)--(H2);
\draw (C)--(H3);
\draw (C)--(H4);
\draw[|-Latex, line width=1pt,blue](H1.-135)--(C.135);
\draw[|-Latex, line width=1pt,blue](H2.45)--(C.-45);
\draw[|-Latex, line width=1pt,blue](H3.135)--(C.45);
\draw[|-Latex, line width=1pt,blue](H4.-45)--(C.-135);
\end{tikzpicture}
\end{document}
```

You may think that this is non-polar molecule but it is not:
(Difluoromethane, ${}\ce{CH2F2}{}$)

```tikz
\usepackage{amsmath}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}
\node[font=\fontsize{14}{14}](C) at (0,0){$\mathrm{O}$};
\node[font=\fontsize{14}{14}](H1) at (0,2){$\mathrm{F}$};
\node[font=\fontsize{14}{14}](H2) at (0,-2){$\mathrm{F}$};
\node[font=\fontsize{14}{14}](H3) at (2,0){$\mathrm{H}$};
\node[font=\fontsize{14}{14}](H4) at (-2,0){$\mathrm{H}$};
\draw (C)--(H1);
\draw (C)--(H2);
\draw (C)--(H3);
\draw (C)--(H4);
\draw[|-Latex, line width=1pt,blue](C.135)--(H1.-135);
\draw[|-Latex, line width=1pt,blue](C.-45)--(H2.45);
\draw[|-Latex, line width=1pt,blue](H3.135)--(C.45);
\draw[|-Latex, line width=1pt,blue](H4.-45)--(C.-135);
\end{tikzpicture}
\end{document}
```

It is a polar molecule. Why? We need to take a look at its molecular geometry:

```tikz
\usepackage{amsmath}
\usetikzlibrary{arrows.meta,3d,calc}

\newcommand{\wedgebond}[3][black]{% [color]{start}{end} 
\fill[#1] (#2) -- ($(#3)!2.5pt!90:(#2)$) -- ($(#3)!2.5pt!-90:(#2)$) -- cycle;
}

\newcommand{\dashbond}[3][black]{% [color]{start}{end}
\begin{scope}
\clip (#2) -- ($(#3)!3pt!90:(#2)$) -- ($(#3)!3pt!-90:(#2)$) -- cycle;
\draw[#1, dashed, dash pattern=on 1.2pt off 1.5pt, line width=6pt] (#2) -- (#3);
\end{scope}
}
\begin{document}
\begin{tikzpicture}
\node[font=\fontsize{14}{14}](C) at (0,0,0){$\mathrm{O}$};
\node[font=\fontsize{14}{14}](H1) at (0,0,3){$\mathrm{H}$};
\node[font=\fontsize{14}{14}](H2) at (2.8284,0,-1){$\mathrm{F}$};
\node[font=\fontsize{14}{14}](H3) at (-1.4142,2.4495,-1){$\mathrm{H}$};
\node[font=\fontsize{14}{14}](H4) at (-1.4142,-2.4495,-1){$\mathrm{F}$};

\draw (C)--(H1);
\draw (C)--(H2);
\dashbond{C}{H3};
\wedgebond{C}{-1.0142,-2.0495,-0.6};

\draw[Latex-|, line width=1pt,blue](C.60)--(H3.-15);
\draw[|-Latex, line width=1pt,blue](C.45)--(H2.135);
\draw[Latex-|, line width=1pt,blue](C.180)--(H1.90);
\draw[|-Latex, line width=1pt,blue](C.-90)--(H4.30);
\draw[|-Latex, line width=1pt,red](C.-45)--(2.8284,-2.4495,-1);
\end{tikzpicture}
\end{document}
```

The molecular geometry implies that difluoromethane is polar due to a net dipole moment.
Another example of this is the ubiquitous dihydrogen monoxide molecule:

```tikz
\usepackage{amsmath}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}
\node[font=\fontsize{14}{14}](Ox) at (0,0){$\mathrm{O}$};
\node[font=\fontsize{14}{14}](H1) at (1.635,-1){$\mathrm{H}$};
\node[font=\fontsize{14}{14}](H2) at (-1.635,-1){$\mathrm{H}$};
\draw (Ox)--(H1);
\draw (Ox)--(H2);
\draw[|-Latex, line width=1pt,blue](H1.90)--(Ox.20);
\draw[|-Latex, line width=1pt,blue](H2.90)--(Ox.160);
\draw[|-Latex,line width=1pt,red](Ox.90)--(0,2);
\end{tikzpicture}
\end{document}
```

# Dispersion Forces

Dispersion forces are present in **all** molecules. However, they are primarily used by non-polar molecules.
They are also known as "London Dispersion Forces" or "Vander-Waals Forces"

# Dipole-Dipole Forces

Dipole-Dipole forces are present in **all polar** molecules and create a net dipole moment.

# Hydrogen Bond

Hydrongen Bonds are special Dipole-Dipole forces that exist when a Hydrogen atom _directly_ bonds to a Nitrogen, Oxygen, or Fluorine.

# Ion-Dipole Forces
