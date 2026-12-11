# Alera Robotics

Aplicación web estática de una startup **ficticia** para la Práctica 2, inspirada en la robótica aplicada al ámbito hospitalario. La propuesta, el equipo y las biografías son inventados con fines académicos.

## Mapa de navegación

```text
Inicio (index.html)
├── Solución (public/producto.html)
│   ├── Funcionamiento
│   ├── Casos de uso
│   └── Modalidades
├── Empresa (public/empresa.html)
├── Equipo (public/equipo.html)
│   ├── Lucía Navarro — public/equipo/lucia-navarro.html
│   ├── Mateo Ruiz — public/equipo/mateo-ruiz.html
│   ├── Inés Torres — public/equipo/ines-torres.html
│   └── Pablo Vega — public/equipo/pablo-vega.html
├── Ideas / blog (public/blog.html)
├── Socios y ecosistema (public/socios.html)
├── Contacto (public/contacto.html)
└── FAQ, aviso legal y privacidad (public/faq-legal.html)
    └── Mapa visual del sitio (public/sitemap.html)
```

También se puede consultar el [mapa de navegación visual](public/sitemap.html).

## Diseño del producto

### Propuesta

**Alera Move** es el concepto de un robot móvil autónomo que apoya traslados internos de suministros no clínicos dentro de hospitales. El hospital determina rutas, cargas permitidas y personas autorizadas. El robot se desplazaría por recorridos configurados, se detendría ante obstáculos y requeriría confirmación del personal en la entrega.

La idea se eligió porque la logística interna es una tarea cotidiana que puede consumir tiempo de los equipos sanitarios. El problema que se pretende explorar es la carga de recorridos repetitivos; la necesidad es organizar esos traslados sin interrumpir innecesariamente el trabajo asistencial. La propuesta de valor consiste en apoyar la logística para devolver tiempo a las personas, manteniendo supervisión humana.

El alcance está delimitado deliberadamente: Alera Move no transporta pacientes, no administra tratamientos, no diagnostica y no toma decisiones asistenciales. No se afirma que exista un prototipo, una empresa registrada, certificaciones, validaciones o disponibilidad comercial. Cualquier implementación real exigiría análisis de riesgos, revisión normativa, evaluación de privacidad y ciberseguridad, pruebas y autorización del hospital.

### Modalidades y modelo de negocio propuestos

La web presenta tres modalidades conceptuales: **Explora** (sesión de diagnóstico), **Piloto** (prueba acotada y evaluada) y **Centro** (posible licencia y soporte tras superar validaciones). No se fijan precios por tratarse de una idea académica sin costes o producto real.

## Startup y roles

La misión de Alera Robotics es imaginar soluciones robóticas accesibles, seguras y centradas en las personas para aliviar tareas logísticas repetitivas. Su visión es contribuir a hospitales más humanos y conectados mediante automatización responsable. Sus objetivos son resolver tareas concretas, diseñar con los equipos y validar antes de escalar.

Los cuatro integrantes y sus perfiles son ficticios. La asignación refleja responsabilidades creadas para explicar el organigrama, no la formación ni experiencia de estudiantes reales:

| Integrante ficticio | Rol | Responsabilidad principal | Criterio de asignación |
| --- | --- | --- | --- |
| Lucía Navarro | CEO y CMO | Estrategia, alianzas y comunicación | Interés simulado en dirección y comunicación |
| Mateo Ruiz | CTO | Arquitectura y criterios tecnológicos | Interés simulado en sistemas y robótica |
| Inés Torres | CPO y UX/UI Lead | Visión del producto, investigación y experiencia | Interés simulado en producto, diseño y accesibilidad |
| Pablo Vega | COO y CFO | Operaciones, coordinación y planificación financiera | Interés simulado en organización y análisis |

Los perfiles muestran retratos de stock descargados desde Unsplash y guardados en `images/`. Son recursos ilustrativos: no representan a las personas ficticias ni a los integrantes reales.

**Antes de entregar:** sustituir los nombres, biografías y currículos por los de los integrantes reales; añadir fotografías propias aportadas por cada estudiante y sus enlaces profesionales auténticos. Los retratos de stock son solo para la maqueta y no cumplen el requisito de fotografía personal de la práctica.

## Tecnologías y decisiones técnicas

- **HTML5:** páginas semánticas en español, navegación, formularios, estructura de contenido y metadatos.
- **CSS3:** hoja global en `css/styles.css`, diseño adaptable a móvil, componentes compartidos, estados de foco y preferencia de movimiento reducido.
- **JavaScript:** `js/main.js` controla el menú móvil y valida el formulario de demostración en el navegador.
- **Imágenes:** seis fotografías de stock de Unsplash optimizadas y almacenadas localmente en `images/`: cuatro retratos ilustrativos (320 × 320 px) y dos imágenes de ingeniería y entorno sanitario usadas en la portada, producto, empresa, blog, ecosistema, contacto y transparencia/legal. El mapa del sitio y la página 404 son deliberadamente textuales.
- **Sin dependencias de servidor:** no hay backend, base de datos, analítica ni almacenamiento. El formulario informa que no transmite ni guarda datos y limpia los campos después de validarlos.
- **Recursos externos:** Google Fonts se carga desde su CDN. La web puede cambiarse a fuentes del sistema para evitar esa dependencia.
- **Rutas relativas:** los enlaces y recursos se organizan para funcionar tanto desde la raíz como bajo la ruta de un proyecto de GitHub Pages.

El desarrollo permite practicar estructura semántica, estilos compartidos, navegación entre páginas, accesibilidad básica y validación nativa de formularios.

## Socios y selección del ecosistema

La sección de socios incluye empresas auténticas como **referencias sectoriales**, no como colaboradores de Alera:

- [Mobile Industrial Robots (MiR)](https://mobile-industrial-robots.com/): referencia de robots móviles autónomos para transporte interno.
- [OMRON Robotics](https://robotics.omron.com/): referencia en automatización y movilidad autónoma.
- [Diligent Robotics](https://diligentrobots.com/): referente de robótica de apoyo en entornos sanitarios.
- [Aethon](https://aethon.com/): soluciones de transporte robótico relacionadas con logística hospitalaria.

Se eligieron para contextualizar automatización móvil y servicios hospitalarios. No hay acuerdos, patrocinio ni afiliación con estas empresas; sus marcas pertenecen a sus titulares.

Los retratos del equipo se obtuvieron de imágenes alojadas en Unsplash; son fotografías de stock y se identifican como ilustrativas en cada perfil. Deben reemplazarse por fotografías reales de los estudiantes antes de entregar.

Las imágenes de apoyo son también ilustrativas: `robotics-lab.jpg` procede de [Unsplash](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158) y `healthcare-professional.jpg` de [Unsplash](https://images.unsplash.com/photo-1576091160399-112ba8d25d1d). No muestran prototipos, ensayos ni miembros de Alera Robotics.

| Archivo | Fuente |
| --- | --- |
| `lucia-stock.jpg` | [Unsplash](https://images.unsplash.com/photo-1534528741775-53994a69daeb) |
| `mateo-stock.jpg` | [Unsplash](https://images.unsplash.com/photo-1500648767791-00dcc994a43e) |
| `ines-stock.jpg` | [Unsplash](https://images.unsplash.com/photo-1531123897727-8f129e1688ce) |
| `pablo-stock.jpg` | [Unsplash](https://images.unsplash.com/photo-1506794778202-cad84cf45f1d) |
| `robotics-lab.jpg` | [Unsplash](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158) |
| `healthcare-professional.jpg` | [Unsplash](https://images.unsplash.com/photo-1576091160399-112ba8d25d1d) |

## Organización y trabajo realizado

El repositorio se organiza con `index.html` en la raíz, las páginas secundarias en `public/`, hojas de estilo en `css/` y JavaScript en `js/`. Se construyó una experiencia común de navegación y pie de página, con enlaces relativos para permitir el alojamiento estático.

El equipo ficticio distribuye tareas según los roles de la tabla. Para la entrega real, cada persona deberá registrar sus propias contribuciones diferenciadas mediante al menos tres commits y pushes a lo largo del desarrollo, de acuerdo con las indicaciones de la práctica. No se deben crear commits de manera retroactiva ni atribuir contribuciones a personas que no las hayan realizado.

## Problemas y soluciones previstos

Al ser un prototipo conceptual, no se ha conectado un robot ni se han realizado pruebas en un hospital. Por ello, la web presenta capacidades como propuestas, delimita las funciones y avisa que no existen certificaciones o validaciones reales. Las rutas relativas evitan asumir que GitHub Pages publique el sitio en el dominio raíz. El formulario no requiere backend: utiliza validación del navegador y comunica su carácter local, sin simular un envío exitoso a un servidor.

Antes de una publicación real, el equipo debe sustituir los perfiles ficticios, verificar los enlaces externos y comprobar la web desde la URL final de Pages.

## Publicación y entrega

- **Repositorio:** `https://github.com/hectormolgar/2711b1` (confirmar que corresponde al repositorio de entrega).
- **GitHub Pages:** pendiente de habilitar; URL prevista `https://hectormolgar.github.io/2711b1/` (confirmar después del despliegue).
- **Colaborador requerido:** comprobar que `hectormolgar` tiene acceso al repositorio.
- **Entrega:** incluir URL pública, URL del repositorio, ZIP del repositorio y el historial de Git requerido.

Para publicar, configura GitHub Pages desde la rama principal y la carpeta raíz del repositorio. Después verifica la navegación, recursos, formulario y enlaces en la URL publicada. El historial de `changes.log` incluido en el repositorio debe actualizarse con el comando indicado por la práctica al preparar la entrega; no representa por sí solo las contribuciones futuras del equipo.

## Conclusiones

Alera Move ilustra cómo una idea de robótica hospitalaria puede acotarse a un problema logístico y comunicarse con expectativas realistas. La propuesta pone a las personas y la supervisión profesional por delante de la automatización. El prototipo web reúne los apartados solicitados y sirve para practicar HTML, CSS, JavaScript y organización de contenidos; no prueba la viabilidad clínica o técnica de un robot.

## Licencia

El código de este proyecto se distribuye bajo la licencia MIT incluida en [`LICENSE`](LICENSE). Las marcas y referencias de terceros mantienen sus derechos correspondientes.
