# Control de avance Torre La Fortuna

Página estática (three.js + Supabase). Los datos viven en Supabase (proyecto la-fortuna-control) y los protege la seguridad por rol.
`config.js` solo trae la llave pública (anon) de Supabase, que es pública por diseño.
Los scripts que cargan presupuesto y planos están fuera de este repositorio, en la carpeta del cliente.
