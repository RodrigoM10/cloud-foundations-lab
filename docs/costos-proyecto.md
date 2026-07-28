# Estimación de costos — {{PROJECT_NAME}}

**Presupuesto mensual objetivo:** USD 20
**Región:** us-east-1
**Fecha:** 27/7/2026

Este archivo es la sección de costos del entregable del proyecto. **No es opción-múltiple** — cada respuesta requiere que hayas mirado el output, la arquitectura, y hayas decidido.

---

## Preguntas para el arranque (con el `services.json` de ejemplo)

Corré `python3 pricing.py` sobre el ejemplo tal como viene y respondé:

**Q1.** ¿Cuál es el costo mensual total on-demand?
> $  61.93

**Q2.** Listá los top 3 servicios por costo, con % del total:
1. nat-gateway (network) — $32.85 (53.04 % del total)
2. rds-db-t3-micro (db) — $12.41 (20.03 % del total)
3. web-tier-ec2 (compute) — $7.59 (12.25 % del total)

**Q3.** De esos top 3, ¿cuántos son **compute**? ¿Cuántos son **storage** o **network**?
> compute: 1, storage: 0, network: 1.

**Q4.** Aplicá Savings Plan y Spot: ¿cuánto ahorrás sobre el total?
> $   3.73

**Q5.** ¿La optimización SP + Spot alcanza para entrar en tu budget de {{BUDGET}}?
>  no

---

## Desafío 1 — Cambiar la arquitectura, no el descuento

**Contexto:** el NAT Gateway es de lejos el servicio más caro del ejemplo (~$32/mes solo por estar prendido 24/7). No hay Savings Plan ni Spot para NAT. Pero en el lab 07 vimos que **VPC endpoints** pueden reemplazarlo cuando el tráfico privado va sólo a AWS (ej. a S3).

**Q6.** Editá `services.json`: reemplazá la línea del `nat-gateway` por un **VPC endpoint para S3** (unit_price ~$0.01/hora * 730hs = ~$7.3/mes). Corré `pricing.py` de nuevo.

- Costo mensual total nuevo (optimizado): $32.65
- Ahorro vs. el original: $3.73
- ¿Ahora entra en el budget? No

**Q7.** ¿Qué tipo de tráfico **rompería** esta decisión? (pista: los VPC endpoints Gateway solo sirven para S3 y DynamoDB)
> Rompería cualquier tráfico que necesite salir a Internet pública. Tráfico real (aws) necesita EC2 Sirviendo HTTP, NAT, Balanceo y paquetes que se mueven.

---

## Desafío 2 — Ajustar a un budget agresivo

**Contexto:** el equipo te dice que el proyecto tiene que caber en **$25/mes**. Con lo que vimos, no hay forma con la arquitectura del ejemplo. Hay que decidir tradeoffs.

**Q8.** Diseñá 2 opciones para entrar en $25:

**Opción A — recortar servicios:**
- Qué sacás: Sacar servicio gestionadode base de datos (rds-db-t3-micro). Utilizo una base de datos propia (self -managed) en Postgres o SQLite, en mi instancia de EC2. (LAB 8)
- Qué se pierde en producto: Pierdo gestion automatizada (Backups, Multi-AZ, etc.) El equipo asume la carga operativa de la DB.
- Costo final estimado: Sacando el costo de RDS ($12.41) el Costo optimizado final estimado es de $20.24/mes (Entra en presupuesto)

**Opción B — cambiar dimensionamiento:**
- Qué instance class bajás: 
> Migramos la EC2 de t3.micro a un procesador ARM más barato como t4g.nano con un Auto Scaling Group (ASG) (Escalado Horizontal)
- Qué storage class cambiás (Standard → IA/Glacier): 
> Cambiamos los 100 GB del s3-data-lake a S3 Standard-IA (Infrequent Access) (Entorno dev/test)
- Qué uso mensual reducís: 
> Asumiendo que es entorno Dev/test. Apago base de datos RDS y la instancia EC2 fuera del horario laboral y los fines de semana. Reduzco las horas de uso al mes y reduzco el tráfico de salida.
- Costo final estimado: 
> Asumiendo que reduzco la mitad de tiempo de uso y el trafico: Costo estimado $ 7 RDS, $3.6 data-egress, $4 en EC2. Costo optimiazado final estimado es de $18/mes (Entra en presupuesto)

**Q9.** ¿Cuál elegirías y por qué? (una decisión, no las dos)
> OPCION B (Right Sizing y Apago lo Ocioso). Bajo el tamaño, mismo servicio + barato y si no corre, no se cobra. Si quito RDS, los dev deben operar y controlar mucho mas (al migrar a produccion puede ser un problema). Entonces, mantengo topologia de red y servicios gestionados, pero ajusto tamaño, muevo datos frios a Starndar-IA y apago infraestructura cuando el equipo no trabaja.

---

## Desafío 3 — Escalar para producción

**Contexto:** el proyecto pasó a producción. Requerimientos: Multi-AZ en la DB, 3x el tráfico, 5x el storage en S3, ELB con health checks.

**Q10.** Escribí un `services.production.json` con las siguientes modificaciones sobre el ejemplo:
- `rds-db-t3-micro`: Multi-AZ (duplicar unit_price a $0.034)
- `s3-data-lake`: 500 GB
- `s3-requests`: 1500 k-req
- `data-egress`: 150 GB
- Agregar un `alb`: 730 hs * $0.0225/hs + 1 LCU/mes * $0.008/LCU-hs

**Q11.** ¿Qué budget mínimo necesitás para prod? 
> On-Demand ($89.66), Optimizado ($85.92)
**Q12.** ¿Cuánto más caro es prod vs dev? Xn/veces
> Si tomo el ejemplo original Optimizado: $85.92 / $32.65 = 2.6 veces más caro). Si tomo ejemplo de desafio 2 (opcion B): $85.92 / $18.00 = 4.7 veces más caro.
---

## Tu proyecto real

**Q13.** Reemplazá los servicios del ejemplo por los del **stack real de tu proyecto final**. Ajustá `unit_price` con la [calculadora AWS oficial](https://calculator.aws/) y `monthly_usage` con la estimación real del equipo.

Salida final de `python3 pricing.py --budget {{BUDGET}}`:

```
_pegar aquí el output completo_
```

**Q14.** ¿Cumple el budget? Si sí, ¿con qué margen? Si no, ¿qué decidieron cambiar?
> _respuesta con justificación_

---

## Red de seguridad configurada

- [ ] `create-budget.sh` corrido contra AWS real
- [ ] Alerta al 80% ACTUAL confirmada (mail recibido de test)
- [ ] Alerta al 100% FORECASTED activa
- [ ] Mail del grupo (no default)

---

## Fuentes usadas

- [AWS Pricing Calculator](https://calculator.aws/)
- [EC2 pricing](https://aws.amazon.com/ec2/pricing/)
- [S3 pricing](https://aws.amazon.com/s3/pricing/)
- [NAT Gateway pricing](https://aws.amazon.com/vpc/pricing/)
- Otras: _completar_
