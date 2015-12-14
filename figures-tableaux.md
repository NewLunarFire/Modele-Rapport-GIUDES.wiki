# Figures et Tableaux #

## Figures ##
Pour créer une figure dans LaTeX, utiliser le format suivant:

```latex
\begin{figure}[h!]
\centering
\includegraphics[largeur]{fichier}
\caption{légende}
\end{figure}
```

Cela créera une figure centrée au bon endroit dans la page et la numérotation se fait tout seul.

## Tableaux ##
Pour créér un tableau dans LaTeX, utiliser le format suivant:

```latex
\begin{table}[h!]
\centering
\begin{tabular}{llr}
\hline
Ligne d'en-tête
\hline
\hline
Contenu
\hline
\end{tabular}
\caption{Légende}
\end{table}
```

Cela crée un tableau tel que défini dans la spec IEEE, centré dans la page. Contient une ligne au-dessus, une ligne en-dessous et deux lignes entre l'en-tête et le contenu du tableau. De plus, on peut rajouter une légende dans caption et la numérotation se fait tout seul, indépendamment de celle des figures.