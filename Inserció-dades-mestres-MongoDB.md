A principi de curs cal generar una base de dades nova!

#  Usuaris
Pendent de codificar el password!

`db.usuaris.insertMany([{ "user" : "mboada", "password" : "mb", "rol" : "teacher", "nom" : "Miquel Boada", "cursos" : [ "2DAW", "2DAM" ] }, {  "user" : "gbarris", "password" : "gb",  "rol" : "student", "nom" : "Guillem Barris", "cursos" : [ "2DAW" ] }, { "user" : "aasix", "password" : "aa", "rol" : "student", "nom" : "Alumne 2ASIX", "cursos" : [ "2ASIX" ] }, {  "user" : "acalvo", "password":"ac", "rol" : "student", "nom" : "Alex Calvo", "cursos" : [ "2DAW" ] }, { "user" : "jcasamitjana", "password" : "jc", "rol" : "student", "nom" : "Jaume Casamitjana", "cursos" : [ "2DAW", "2DAM" ] }] )`

Per a codificar el password utilitzem l'equivalent a l'adreça http://localhost:4200/passwords . Ens genera un password amb el sistema bcrypt. Guardem aquest password directament a la base de dades. Exemple:

`db.usuaris.insertMany([{ "user" : "mboadah", "password" : "a2$mVYBsLOrlP0JGLNsqnS6QexC28B7UvMtp3nAaHZhz8hGLN.DAfDQ.", "rol" : "teacher", "nom" : "Miquel Boada Hash", "cursos" : [ "2DAW", "2DAM" ] }] )`


# Rúbrica

**Assisteix a les classes amb puntualitat**

**Compleix els terminis de lliurament**

**Realitza les tasques deforma autònoma**

**Tracta les persones amb educació**


## Cal fer una rúbrica per curs

`db.capacitats.insertMany([
          { "curs" : "2DAW", "capacitats" : 
                  [ 
                      { "capacitat" : "puntualitat", 
                        "valoracio" : [ 
                                        { "nom" : "Menys d'un 95%", "min" : 6, "max" : 10 }, 
                                        { "nom" : "Menys d'un 75%", "min" : 3, "max" : 6 }, 
                                        { "nom" : "Menys d'un 65%", "min" : 0, "max" : 3 } 
                                      ] 
                     }, 
                     { "capacitat" : "terminis", 
                        "valoracio" : [ 
                                        { "nom" : "Menys d'un 95%", "min" : 6, "max" : 10 }, 
                                        { "nom" : "Menys d'un 75%", "min" : 3, "max" : 6 }, 
                                        { "nom" : "Menys d'un 65%", "min" : 0, "max" : 3 } 
                                      ] 
                     }
                  ] 
          }
])`