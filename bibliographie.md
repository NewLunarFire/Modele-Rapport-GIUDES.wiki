# Bibliographie #

## Créer des références bibliographiques ##

Pour créer une référence à un document ou une page trouvée sur le web.

```
@electronic{Identificateur,
  title = {{Titre de la ressource}},
  author = {Auteur},
  year = {Annéee},
  month = {Jour et Mois},
  organization = {Organisation},
  url = {URL de la ressource},
}
```

Pour référencer une fiche technique.

```
@misc{Identificateur,
	title = {{Fiche technique deapièce}},
	url = {URL de la fiche technique}
}
```

## Citer dans un document ##

Pour citer une ou des références dans votre fichier Latex, utilisez la commande *cite*. Si vous avez plusieurs références pour ce passage, séparez les identificateurs par une virgule

```latex
\cite{ID1,ID2,ID3}
```

## Afficher la bibliographie ##

Pour afficher la bibliographie dans le document, vous devez mettre

```latex
\bibliographystyle{ieeetran-fr}
\bibliography{IEEEabrv,Nom du fichier bib sans extension}
```