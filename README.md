# Freddy Marcano

Estudio Ingeniería en Informática en la Universidad Nacional Experimental de Guayana (UNEG). Me interesa la arquitectura de software, especialmente el diseño de bases de datos y la gestión de permisos.

> Busco una pasantía o un puesto júnior en **seguridad de aplicaciones**, **bases de datos** o **redes**.

## Proyectos destacados

### [MES metalúrgico](https://github.com/Freddyedee/metallurgical-mes)

**¿Debería un administrador de cuentas poder cambiar los parámetros de una planta?** En el sistema que desarrollamos para plantas concentradoras de mineral, separamos la gestión de usuarios del control de la producción.

- Diseñé una matriz de **8 roles y 57 permisos** e implementé el control de acceso en el servidor.
- Configuré los permisos en PostgreSQL para que la aplicación pueda registrar eventos de auditoría sin alterar ni borrar los anteriores.
- Automaticé pruebas unitarias con Vitest y **6 pruebas de extremo a extremo con Playwright**. Una de ellas comprueba que el servidor rechace solicitudes de una sesión revocada.

[Pruebas de control de acceso](https://github.com/Freddyedee/metallurgical-mes/blob/main/tests/e2e/access-control.spec.ts) · [Decisiones de arquitectura del equipo](https://github.com/Freddyedee/metallurgical-mes/pull/23)

### Decarrerita

En esta plataforma universitaria de transporte ayudé a elegir las tecnologías y a separar las reglas de negocio del acceso a los datos.

- Colaboré en el diseño de un esquema de **24 modelos en Prisma** que relaciona usuarios, vehículos, viajes y billeteras virtuales.
- Escribí consultas SQL para calcular las comisiones de viajes completados y generar reportes de pagos a conductores.

<details>
<summary>Ver ejemplo SQL con datos ficticios</summary>

**¿Cómo evito cobrar una comisión por un viaje cancelado?** Filtro los viajes completados antes de sumar sus importes. En este ejemplo, la comisión es del 30 % y los importes están en centavos.

```sql
WITH viajes (id, estado, importe_centavos) AS (
    VALUES (1, 'COMPLETADO', 1200),
           (2, 'CANCELADO',  9000),
           (3, 'COMPLETADO',  800)
),
resumen AS (
    SELECT COUNT(*) AS viajes_completados,
           COALESCE(SUM(importe_centavos), 0) AS total_centavos
    FROM viajes
    WHERE estado = 'COMPLETADO'
)
SELECT viajes_completados,
       total_centavos,
       ROUND(total_centavos * 0.30) AS comision_centavos
FROM resumen;
```

| Viajes completados | Total en centavos | Comisión en centavos |
| ---: | ---: | ---: |
| 2 | 2.000 | 600 |

El viaje cancelado de 9.000 centavos queda fuera del cálculo. Si todos los viajes se cancelan, los tres resultados son cero.

</details>

## Otros proyectos

| Proyecto | Mi aporte |
| --- | --- |
| [Rastreador web en C++](https://github.com/Freddyedee/ProyectoRastreadorWeb) | Modelé las páginas como un grafo y usé búsqueda en anchura (BFS) para recorrer los enlaces sin repetir visitas. |
| [Catálogo de productos con Qt](https://github.com/Freddyedee/Proyecto-tpII) | Desarrollé una aplicación de escritorio en C++17 y QML que recomienda productos según las preferencias de cada usuario. |

## Tecnologías y formación

- **Desarrollo web y datos** · `TypeScript` `Next.js` `PostgreSQL` `Prisma` `SQL`
- **Pruebas automatizadas** · `Vitest` `Playwright`
- **Aplicaciones de escritorio** · `C++17` `Qt` `QML`

Actualmente estudio los fundamentos teóricos de redes y la comunicación entre sistemas.
