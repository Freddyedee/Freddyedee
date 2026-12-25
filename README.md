# Freddy Marcano

Estudio Ingeniería en Informática en la Universidad Nacional Experimental de Guayana (UNEG). Me interesa cómo diseñar una aplicación para que cada persona pueda consultar y modificar solo los datos que le corresponden.

Busco una pasantía o un puesto júnior en **seguridad de aplicaciones o bases de datos**. Trabajo con TypeScript, Next.js, PostgreSQL y Prisma. También desarrollo en C++ y estudio fundamentos de redes.

## [MES metalúrgico](https://github.com/Freddyedee/metallurgical-mes)

**¿Debería un administrador de cuentas poder cambiar los parámetros de una planta?** En este proyecto en equipo separamos ambas responsabilidades. Diseñé una matriz de **8 roles y 57 permisos** y llevé la validación al servidor.

Automaticé pruebas unitarias con Vitest y seis pruebas de extremo a extremo con Playwright. Una comprueba qué ocurre con las sesiones activas cuando se revoca el acceso de un usuario.

[Revisar las pruebas de acceso](https://github.com/Freddyedee/metallurgical-mes/blob/main/tests/e2e/access-control.spec.ts) · [Ver las decisiones de arquitectura](https://github.com/Freddyedee/metallurgical-mes/pull/23)

## Decarrerita

En esta plataforma universitaria de transporte colaboré en el diseño de **24 modelos en Prisma**. Escribí consultas SQL para calcular comisiones de viajes completados y preparar reportes de pagos a conductores.

<details>
<summary>Ver un ejemplo de SQL con datos ficticios</summary>

¿Cómo se evita que un viaje cancelado aumente los ingresos del reporte? En este ejemplo simplificado, el filtro se aplica antes de calcular la comisión del 30 %. Los importes están en centavos.

```sql
WITH viajes (id, estado, importe_centavos) AS (
    VALUES (1, 'COMPLETADO', 1200),
           (2, 'CANCELADO',  9000),
           (3, 'COMPLETADO',  800)
)
SELECT COUNT(*) AS viajes_completados,
       COALESCE(SUM(importe_centavos), 0) AS total_centavos,
       ROUND(COALESCE(SUM(importe_centavos), 0) * 0.30) AS comision_centavos
FROM viajes
WHERE estado = 'COMPLETADO';
```

El resultado esperado es de **2 viajes, 2.000 centavos en total y 600 de comisión**. Si los tres viajes se cancelan, los tres valores deben quedar en cero.

</details>

## Otros proyectos

- [Rastreador web en C++](https://github.com/Freddyedee/ProyectoRastreadorWeb). Representé páginas y enlaces como un grafo dirigido. Usé búsqueda en anchura y un registro de visitas para evitar solicitudes repetidas.
- [Catálogo de productos con Qt](https://github.com/Freddyedee/Proyecto-tpII). Creé una aplicación de escritorio en C++17 y QML que recomienda productos según las preferencias de cada usuario.
