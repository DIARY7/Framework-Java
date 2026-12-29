# Framework Java MVC

Un framework web MVC pour Java, écrit à la main au-dessus de l'API Servlet et inspiré de **Spring MVC**.

Un `FrontController` unique reçoit les requêtes, trouve la méthode de contrôleur associée grâce aux annotations et à la réflexion, remplit ses paramètres, puis renvoie du texte, du JSON ou une page JSP.

![Java](https://img.shields.io/badge/Java-17%2B-orange)
![Jakarta Servlet](https://img.shields.io/badge/Jakarta%20Servlet-6.0-blue)
![Tomcat](https://img.shields.io/badge/Tomcat-10.1-yellow)

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Configuration](#configuration)
- [Démarrage rapide](#démarrage-rapide)
- [Guide d'utilisation](#guide-dutilisation)
- [Référence des annotations](#référence-des-annotations)
- [Structure du projet](#structure-du-projet)
- [Limites connues](#limites-connues)

## Fonctionnalités

- **Routage par annotations** : `@Url`, `@GET`, `@POST`, avec détection des doublons au démarrage
- **Détection automatique des contrôleurs** dans un package configuré
- **Liaison des paramètres** de requête, simples ou sous forme d'objets (`emp.nom` → `Employe.nom`)
- **Validation de formulaire** : `@Required`, `@Email`, `@Numeric`, `@Date`, avec retour des erreurs et des valeurs saisies dans la JSP
- **Réponses JSON** avec `@RestApi` (Gson)
- **Upload de fichiers** avec `Part`
- **Session simplifiée** avec `CustomSession`
- **Authentification par rôles**, au niveau de la méthode (`@Auth`) ou de la classe (`@AuthCtrl`), avec exceptions (`@Anonymous`)
- **Redirection** avec `ModelView`

### Équivalences avec Spring MVC

| Ce framework | Spring |
|---|---|
| `FrontController` | `DispatcherServlet` |
| `@AnnotationCtrl` | `@Controller` |
| `@Url` + `@GET` / `@POST` | `@GetMapping` / `@PostMapping` |
| `@Param` | `@RequestParam` / `@ModelAttribute` |
| `@RestApi` | `@ResponseBody` |
| `ModelView` | `ModelAndView` |
| `@Auth`, `@AuthCtrl` | `@Secured` (Spring Security) |

## Prérequis

- JDK 17 ou plus
- Un serveur compatible **Jakarta Servlet** (packages `jakarta.*`), par exemple Tomcat 10.1
- [Gson](https://github.com/google/gson)

## Installation

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/DIARY7/Framework-Java.git
   cd Framework-Java
   ```

2. Créer un dossier `lib/` et y placer `gson.jar` et `servlet-api.jar` (ce dernier est fourni dans le dossier `lib` de Tomcat).

3. Compiler et créer le JAR :

   ```bash
   # Linux / macOS / Git Bash
   javac -encoding UTF-8 -cp "lib/*" -d bin $(find src -name "*.java")
   jar cvf framework.jar -C bin .
   ```

   Sous Windows, `jarification.bat` crée le JAR à partir de `bin/` et le copie dans un projet de test. Adaptez d'abord la variable `lib_test` à votre machine.

4. Copier `framework.jar` et `gson.jar` dans le dossier `WEB-INF/lib` de votre application. N'y copiez pas `servlet-api.jar`, déjà fourni par le serveur.

## Configuration

Déclarer le `FrontController` dans `WEB-INF/web.xml` :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee" version="6.0">

    <servlet>
        <servlet-name>FrontController</servlet-name>
        <servlet-class>mg.itu.prom16.FrontController</servlet-class>
        <init-param>
            <param-name>packageController</param-name>
            <param-value>com.exemple.controller</param-value>
        </init-param>
        <init-param>
            <param-name>baseUrl</param-name>
            <param-value>/mon-app</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>

    <servlet-mapping>
        <servlet-name>FrontController</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>

</web-app>
```

| Paramètre | Rôle |
|---|---|
| `packageController` | Package contenant les contrôleurs (les sous-packages ne sont pas parcourus) |
| `baseUrl` | Partie de l'URL qui précède les routes, en général le contexte de l'application |

> Utilisez `/` et non `/*` comme `url-pattern`, sinon les JSP seraient elles aussi interceptées par le `FrontController`.

## Démarrage rapide

```java
package com.exemple.controller;

import mg.itu.prom16.annotation.*;

@AnnotationCtrl
public class BonjourController {

    @GET
    @Url("/bonjour")
    public String bonjour(@Param(name = "nom") String nom) {
        return "Bonjour " + nom;
    }
}
```

`http://localhost:8080/mon-app/bonjour?nom=Diary` affiche `Bonjour Diary`.

## Guide d'utilisation

### Types de retour

| Retour de la méthode | Résultat |
|---|---|
| `String` | Texte écrit directement dans la réponse |
| `ModelView` | Affichage d'une JSP ou redirection |
| N'importe quel objet, avec `@RestApi` | JSON |

### Afficher une vue

```java
@GET
@Url("/accueil")
public ModelView accueil() {
    ModelView mv = new ModelView("page/accueil.jsp");
    mv.addObject("titre", "Bienvenue");
    return mv;
}
```

Dans la JSP : `${titre}`.

### Rediriger

```java
ModelView mv = new ModelView();
mv.setRedirect("/mon-app/accueil");
return mv;
```

Les données ajoutées avec `addObject` ne sont pas conservées après une redirection.

### Récupérer les paramètres

Types pris en charge : `String`, `int`, `double` et `LocalDate` (format `yyyy-MM-dd`).

```java
@GET
@Url("/recherche")
public String recherche(@Param(name = "mot") String mot, @Param(name = "page") int page) { ... }
```

Un paramètre primitif absent ou invalide vaut `0`.

### Recevoir un objet

Les champs du formulaire sont préfixés par le nom donné à `@Param` :

```html
<form action="/mon-app/employe/save" method="post">
    <input type="text" name="emp.nom">
    <input type="text" name="emp.email">
    <input type="number" name="emp.age">
    <input type="date" name="emp.date_embauche">
    <button type="submit">Enregistrer</button>
</form>
```

```java
public class Employe {
    @Required
    private String nom;

    @Email
    private String email;

    @Numeric
    private int age;

    @Date("yyyy-MM-dd")
    @AnnotAttribut(name = "date_embauche")
    private LocalDate dateEmbauche;

    // getters et setters
}
```

La classe doit avoir un constructeur sans argument et un setter par attribut. `@AnnotAttribut` permet d'utiliser dans le formulaire un nom différent de celui de l'attribut.

### Valider un formulaire

Les annotations de validation sont vérifiées pendant la liaison de l'objet. En cas d'erreur, le framework affiche la route indiquée par `setUrlError` :

```java
@GET
@Url("/employe/form")
public ModelView formulaire() {
    return new ModelView("page/form.jsp");
}

@POST
@Url("/employe/save")
public ModelView enregistrer(@Param(name = "emp") Employe emp) {
    ModelView mv = new ModelView("page/succes.jsp");
    mv.addObject("employe", emp);
    mv.setUrlError("/employe/form");
    return mv;
}
```

La JSP du formulaire reçoit deux attributs par champ :

| Attribut | Contenu |
|---|---|
| `default_emp.nom` | Valeur saisie par l'utilisateur |
| `error_emp.nom` | Messages d'erreur, chacun suivi de `;` |

```jsp
<input type="text" name="emp.nom" value="${requestScope['default_emp.nom']}">
<span class="erreur">${requestScope['error_emp.nom']}</span>
```

> La route passée à `setUrlError` doit être en `GET` uniquement. Si elle possède aussi une méthode `@POST`, c'est cette dernière qui est exécutée.

### Renvoyer du JSON

```java
@RestApi
@GET
@Url("/api/employes")
public List<Employe> liste() {
    return service.findAll();
}
```

### Recevoir un fichier

```java
@POST
@Url("/upload")
public String upload(@Param(name = "fichier") Part fichier) throws Exception {
    return fichier.getSubmittedFileName() + " : " + fichier.getSize() + " octets";
}
```

Le formulaire doit utiliser `method="post"` et `enctype="multipart/form-data"`.

### Utiliser la session

Il suffit de déclarer un paramètre `CustomSession`, il est injecté automatiquement.

| Méthode | Effet |
|---|---|
| `get(cle)` | Lit une valeur |
| `add(cle, valeur)` | Ajoute une valeur, sans écraser une valeur existante |
| `update(cle, valeur)` | Ajoute ou remplace une valeur |
| `remove(cle)` | Supprime une valeur |
| `destroy()` | Invalide la session |

### Protéger des routes

Le rôle de l'utilisateur est lu dans la clé `role` de la session. À la connexion, après vérification des identifiants :

```java
session.update("role", "admin");
```

Protéger une méthode :

```java
@Auth(roles = {"admin"})
@GET
@Url("/admin")
public ModelView admin(CustomSession session) { ... }
```

Protéger tout un contrôleur, avec une exception :

```java
@AnnotationCtrl
@AuthCtrl(roles = {"admin", "rh"})
public class RhController {

    @GET
    @Url("/rh")
    public ModelView index(CustomSession session) { ... }

    @Anonymous
    @GET
    @Url("/rh/contact")
    public ModelView contact() { ... }
}
```

> **Important :** le contrôle d'accès n'est effectué que si la méthode déclare un paramètre `CustomSession`. Sans ce paramètre, une méthode annotée `@Auth`, ou située dans une classe `@AuthCtrl`, reste accessible à tous. À l'inverse, une méthode `@Anonymous` ne doit pas le déclarer, sinon une session authentifiée est exigée.

Précisez toujours au moins un rôle : avec une liste vide, l'accès est refusé à tout le monde. Si la classe porte `@AuthCtrl`, ses rôles priment sur ceux de `@Auth`.

## Référence des annotations

| Annotation | Cible | Rôle |
|---|---|---|
| `@AnnotationCtrl` | Classe | Déclare un contrôleur |
| `@Url("/chemin")` | Méthode | Associe une URL à la méthode |
| `@GET` / `@POST` | Méthode | Verbe HTTP (`GET` par défaut) |
| `@RestApi` | Méthode | Convertit le retour en JSON |
| `@Param(name = "...")` | Paramètre | Nom du paramètre de requête |
| `@AnnotAttribut(name = "...")` | Attribut | Nom du champ de formulaire |
| `@Required` | Attribut | Valeur non vide |
| `@Email` | Attribut | Adresse email valide |
| `@Numeric` | Attribut | Nombre entier |
| `@Date("...")` | Attribut | Date `yyyy-MM-dd` (la valeur est obligatoire mais pas encore exploitée) |
| `@Auth(roles = {...})` | Méthode | Restreint la méthode à certains rôles |
| `@AuthCtrl(roles = {...})` | Classe | Restreint tout le contrôleur |
| `@Anonymous` | Méthode | Exception à `@AuthCtrl` |

## Structure du projet

```
Framework-Java/
├── jarification.bat               # Création et copie du JAR (Windows)
└── src/mg/itu/prom16/
    ├── FrontController.java       # Point d'entrée de toutes les requêtes
    ├── annotation/                # Routage, paramètres, authentification
    │   └── Attribut/              # Validation
    └── utilitaire/
        ├── CustomSession.java     # Gestion de la session
        ├── DataAndException.java  # Valeurs saisies et erreurs de validation
        ├── Mapping.java           # Association URL → méthodes
        ├── ModelView.java         # Vue, données et redirection
        ├── Outil.java             # Liaison, validation, JSON, rôles
        └── VerbMethode.java       # Association verbe HTTP → méthode
```

### Cycle d'une requête

1. Au démarrage, le `FrontController` parcourt le package configuré et enregistre les routes.
2. À chaque requête, il cherche la route correspondante (404 si elle n'existe pas).
3. Il vérifie les droits d'accès, puis lie et valide les paramètres.
4. Il exécute la méthode du contrôleur.
5. Il renvoie du JSON, du texte, une JSP, une redirection ou le formulaire avec ses erreurs.

## Limites connues

- La méthode du contrôleur est exécutée **même si la validation échoue** ; seul l'affichage change. Vérifiez les données avant tout enregistrement en base.
- Un champ validé par `@Required` ou `@Email` mais totalement absent de la requête provoque une erreur 500.
- `@Numeric` n'accepte pas les nombres décimaux.
- Appeler une URL existante avec un verbe non prévu renvoie une erreur 500 au lieu de 405.
- Un refus d'accès renvoie une erreur 500 au lieu de 401 ou 403.
- Les réponses sont encodées en ISO-8859-1 et non en UTF-8.
- Avec l'`url-pattern` `/`, les fichiers statiques (CSS, JS, images) renvoient 404, sauf si vous associez leurs extensions au servlet `default` du serveur dans `web.xml`.
- Les contrôleurs doivent se trouver dans `WEB-INF/classes` : ceux placés dans un JAR ne sont pas détectés.

## Auteur

**DIARY7** : [github.com/DIARY7](https://github.com/DIARY7)




