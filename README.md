# Activité Pratique N°1 - Injection des Dépendances

## Description
Ce projet illustre les différentes façons d'implémenter l'injection des dépendances en Java avec le Framework Spring.

## Structure du projet
- `dao` : Interface IDao et son implémentation
- `metier` : Interface IMetier et son implémentation
- `ext` : Implémentation alternative de IDao (DaoImplV2)
- `pres` : Classes de présentation (différentes méthodes d'injection)

## Les 4 méthodes d'injection

### 1. Instanciation Statique
Injection manuelle des dépendances directement dans le code.
**Résultat :** `576.0`

### 2. Instanciation Dynamique
Injection via un fichier de configuration `config.txt` et `Class.forName()`.
**Résultat :** `Res = 1848.0`

### 3. Spring Framework - Version XML
Injection via le fichier `config.xml` avec Spring IoC Container.
**Résultat :** `1848.0`

### 4. Spring Framework - Version Annotations
Injection via les annotations `@Service`, `@Repository`, `@Autowired`.
**Résultat :** `Res = 1848.0`

## Technologies utilisées
- Java 26
- Spring Core 6.2.17
- Spring Context 6.2.17
- Spring Beans 6.2.17
- Maven

## Auteur
**Nassime Khatib** - ENSET