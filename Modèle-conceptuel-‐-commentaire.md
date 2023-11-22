Ce document contient un commentaire du modèle conceptuel, avec d'éventuels exemples.

# Personne 

Les compositeurs et compositrices. C'est une classe objet (persistent item)

## Propriétés

Nom, niveau de formation

# Naissance

Mise au monde. C'est une classe temporelle (temporal entity).

## Propriétés

Date

## Relations

Chaque naissance correspond à un lieu et à une personne.

# Mort

Décès. C'est une classe temporelle (temporal entity).

## Propriétés

Date

## Relations

Chaque décès correspond à un lieu et à une personne.

# Exercice

Durée de la pratique d'un métier. C'est une classe temporelle (temporal entity)

## Propriétés

Date de début, date de fin

## Relations

Chaque exercice relie une personne à un métier.

# Métier

Activité professionnelle. C'est une classe objet (persistant item)

## Propriétés

Nom, définition

# Oeuvre

Les compositions, dans notre cas des comédies musicales. C'est une classe objet (persistent item)

## Propriétés

Nom, année de première production, nombre de productions majeures, type de comédie, inspiration, adaptation

Exemple: "Rent" a été produit pour la première fois en 1993, a été produit dans un cadre majeur 5 fois, et est inspiré d'un livre.

## Relations

Une oeuvre a été créée par une ou plusieurs personnes

# Production

Durée de la plus longue production d'une comédie musicale. C'est une classe temporelle (temporal entity).

## Propriétés

Date de début, date de fin

## Relations

Chaque production correspond à une oeuvre et à un lieu.

# Lieu

Les endroits géographiques. C'est une classe objet (persistent item)

## Propriétés

Nom, longitude, latitude

## Relations

A chaque lieu correspond un type de lieu. 

# Type de lieu

Précise les différents types de lieu.

## Propriétés

Nom


