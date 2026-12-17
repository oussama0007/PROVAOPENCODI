# FarmaGest

## Descripcio del projecte

Aplicacio web per gestionar una farmacia.

## Tecnologies

- Backend: Laravel i PHP.
- Frontend: React i Vite.
- Base de dades: MySQL.
- Autenticacio: Laravel Sanctum i Google OAuth.
- Documentacio API: Scramble.

## Arquitectura

- backend/: Laravel REST API.
- frontend/: React.
- Panell d'administracio separat amb Laravel Blade.

## Base de dades

- users
- products
- categories
- suppliers
- stock_movements
- reservations

## Rols

- admin: gestio general, usuaris i rols.
- employee: gestio de productes, compres, vendes, estoc i reserves.
- customer: consulta de productes i gestio de les seves reserves.

Els visitants poden consultar el cataleg public.

Els empleats necessiten l'aprovacio de l'administrador.
Els clients no poden accedir a les dades internes.

## Normes de codi

- Escriure codi simple, clar i facil d'entendre.
- Utilitzar noms de variables en angles.
- Utilitzar noms de taules en plural i minuscules.
- Utilitzar models en singular.
- Utilitzar Eloquent per gestionar la base de dades.
- Utilitzar Form Requests per validar les dades.
- Utilitzar API Resources per retornar JSON.
- Separar components, pagines, serveis i hooks de React.
- No utilitzar llibreries innecessaries.

## Seguretat

- Validar les dades al backend i al frontend.
- Protegir les rutes segons el rol.
- Verificar el correu electronic.
- No guardar contrasenyes en text pla.
- No publicar fitxers .env ni claus secretes.
- No permetre vendes sense estoc ni de productes caducats.
- Actualitzar l'estoc i registrar el moviment en una transaccio.
- Les reserves son simulades i sense pagament en linia.

## Disseny

- Interficie en catala.
- Disseny responsive i mobile-first.
- Accessibilitat WCAG 2.1 AA.
- Lighthouse Accessibility minim del 90%.
- Dark Mode i finestres modals.

## Normes per a l'agent IA

- Treballar pas a pas.
- Explicar els canvis realitzats.
- No modificar fitxers que no siguin necessaris.
- No afegir funcionalitats no demanades.
- Comprovar el funcionament del codi.
- Seguir els requisits de l'enunciat.
- No fer commits ni push sense autoritzacio de l'estudiant.
- Proposar un missatge descriptiu per a cada commit.
- No continuar amb el seguent pas sense autoritzacio.
