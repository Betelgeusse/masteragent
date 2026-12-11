# Comanda e informe

La comanda es lo único que viaja entre niveles de la organización. Los agentes no se hablan entre sí: un agente devuelve una comanda y la sesión principal (el despachador) la entrega al siguiente. Reglas en [README.md](README.md#comandas).

## Comanda (baja)

```
COMANDA <fecha>-<n>
De: <puesto que ordena>
Para: <puesto que ejecuta>
Qué: <la orden, en 1–3 líneas>
Listo cuando: <cómo se sabe que está bien>
Devolver a: <puesto que recibe el informe>
Presupuesto: <agentes restantes, aprobado por el CEO> · Salto: <1 o 2>
```

Si falta un campo, el despachador la rechaza.

## Informe (sube)

```
INFORME <id de la comanda>
Hecho: ...
Decidí: ...
No pude: ...
Escalo: <lo que debe decidir el nivel de arriba, o "nada">
Corrección propuesta: <para un puesto subordinado, formato de README, o "ninguna">
```
