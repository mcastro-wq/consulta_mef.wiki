<html>
<body>
<!--StartFragment-->
Columna | Tipo | Etiqueta | Descripción
-- | -- | -- | --
ANO_EJE | numeric | ANO_EJE | Año de ejecución del presupuesto.
MES_EJE | numeric | MES_EJE | Mes de ejecución del presupuesto.
NIVEL_GOBIERNO | text | NIVEL_GOBIERNO | Código (letra) que identifica el Nivel de Gobierno: E, R, M; para Nacional, Regionales y Locales, respectivamente.
NIVEL_GOBIERNO_NOMBRE | text | NIVEL_GOBIERNO_NOMBRE | Descripción de Nivel de Gobierno: Nacional, Regionales, Locales.
SECTOR | text | SECTOR | Código de Sector al que pertenece la Entidad.
SECTOR_NOMBRE | text | SECTOR_NOMBRE | Descripción de código del Sector al que pertenece la Entidad.
PLIEGO | text | PLIEGO | Código de Pliego al que pertenece la Entidad.
PLIEGO_NOMBRE | text | PLIEGO_NOMBRE | Descripción de código del Pliego al que pertenece la Entidad.
SEC_EJEC | text | SEC_EJEC | Código que identifica a una Entidad.
EJECUTORA | text | EJECUTORA | Código de la cadena institucional que identifica a una Entidad.
EJECUTORA_NOMBRE | text | EJECUTORA_NOMBRE | Nombre de la Entidad.
DEPARTAMENTO_EJECUTORA | text | DEPARTAMENTO_EJECUTORA | Código de departamento donde se ubica la Entidad.
DEPARTAMENTO_EJECUTORA_NOMBRE | text | DEPARTAMENTO_EJECUTORA_NOMBRE | Nombre de departamento donde se ubica la Entidad.
PROVINCIA_EJECUTORA | text | PROVINCIA_EJECUTORA | Código de provincia del departamento donde se ubica la Entidad.
PROVINCIA_EJECUTORA_NOMBRE | text | PROVINCIA_EJECUTORA_NOMBRE | Nombre de provincia del departamento donde se ubica la Entidad.
DISTRITO_EJECUTORA | text | DISTRITO_EJECUTORA | Código de distrito de la provincia del departamento donde se ubica la Entidad.
DISTRITO_EJECUTORA_NOMBRE | text | DISTRITO_EJECUTORA_NOMBRE | Nombre de distrito de la provincia del departamento donde se ubica la Entidad.
SEC_FUNC | numeric | SEC_FUNC | Código de meta.
PROGRAMA_PPTO | numeric | PROGRAMA_PPTO | Código de Programa Presupuestal.
PROGRAMA_PPTO_NOMBRE | text | PROGRAMA_PPTO_NOMBRE | Descripción del Programa Presupuestal.
TIPO_ACT_PROY | numeric | TIPO_ACT_PROY | Código que muestra si es proyecto o producto.
PRODUCTO_PROYECTO | numeric | PRODUCTO_PROYECTO | Código que identifica a un proyecto o producto.
PRODUCTO_PROYECTO_NOMBRE | text | PRODUCTO_PROYECTO_NOMBRE | Descripción de un proyecto o producto.
ACTIVIDAD_ACCION_OBRA | numeric | ACTIVIDAD_ACCION_OBRA | Código que identifica a una Actividad/Acción de inversioón u obra.
ACTIVIDAD_ACCION_OBRA_NOMBRE | text | ACTIVIDAD_ACCION_OBRA_NOMBRE | Descripción de una Actividad/Acción de inversión u obra.
FUNCION | text | FUNCION | Código de Función.
FUNCION_NOMBRE | text | FUNCION_NOMBRE | Corresponde al nivel máximo de agregación de las acciones a tomar, orientadas a la ejecución de un determinado tema.
DIVISION_FUNCIONAL | text | DIVISION_FUNCIONAL | Código de División Funcional.
DIVISION_FUNCIONAL_NOMBRE | text | DIVISION_FUNCIONAL_NOMBRE | Corresponde al nivel de agregación de las acciones a tomar, orientadas a la ejecución de un determinado tema.
GRUPO_FUNCIONAL | text | GRUPO_FUNCIONAL | Código de Grupo Funcional.
GRUPO_FUNCIONAL_NOMBRE | text | GRUPO_FUNCIONAL_NOMBRE | Corresponde al tercer nivel de agregación de las acciones a tomar, orientadas a la ejecución de un determinado tema.
META | text | META | Secuencial que se incrementará desde '00001' en adelante cada vez que exista para diferentes metas (sec_func) la misma combinación: Función + División Funcional + Grupo Funcional + Producto/Proyecto + Act/AccInv/Obra. Lo diferenciará la Finalidad.
FINALIDAD | text | FINALIDAD | Código de Finalidad.
META_NOMBRE | text | META_NOMBRE | Descripción de la Finalidad.
DEPARTAMENTO_META | text | DEPARTAMENTO_META | Código de Departamento del Ubigeo de la meta.
DEPARTAMENTO_META_NOMBRE | text | DEPARTAMENTO_META_NOMBRE | Nombre del departamento del Ubigeo de la meta.
FUENTE_FINANCIAMIENTO | text | FUENTE_FINANCIAMIENTO | Código de la Fuente de Financimiento que agrupa a uno o más Rubros.
FUENTE_FINANCIAMIENTO_NOMBRE | text | FUENTE_FINANCIAMIENTO_NOMBRE | Descripción de la Fuente de Financiamiento.
RUBRO | text | RUBRO | Código del Rubro que puede utilizar la Entidad.
RUBRO_NOMBRE | text | RUBRO_NOMBRE | Descripción del Rubro.
TIPO_RECURSO | text | TIPO_RECURSO | Código del Tipo de Recurso.
TIPO_RECURSO_NOMBRE | text | TIPO_RECURSO_NOMBRE | Descripción del Tipo de Recurso.
CATEGORIA_GASTO | numeric | CATEGORIA_GASTO | Código de la Categoria de Gasto.
CATEGORIA_GASTO_NOMBRE | text | CATEGORIA_GASTO_NOMBRE | Descripción de la Categoría de Gasto.
TIPO_TRANSACCION | numeric | TIPO_TRANSACCION | Número que identifica si es Gasto (2) o Ingreso (1). Para este reporte, siempre se presentará el número 2.
GENERICA | numeric | GENERICA | Mayor nivel de agregación de los clasificadores de gasto.
GENERICA_NOMBRE | text | GENERICA_NOMBRE | Descripción de la Genérica.
SUBGENERICA | numeric | SUBGENERICA | Es el nivel intermedio de agregación (subgenérica nivel 1) de los clasificadores de gasto.
SUBGENERICA_NOMBRE | text | SUBGENERICA_NOMBRE | Descripción de la subgenérica.
SUBGENERICA_DET | numeric | SUBGENERICA_DET | Es el nivel intermedio de agregación (subgenérica nivel 2) de los clasificadores de gasto.
SUBGENERICA_DET_NOMBRE | text | SUBGENERICA_DET_NOMBRE | Descripción de la subgenérica detalle.
ESPECIFICA | numeric | ESPECIFICA | Código de Específica nivel 1. Identifica el detalle del gasto.
ESPECIFICA_NOMBRE | text | ESPECIFICA_NOMBRE | Descripción de la específica.
ESPECIFICA_DET | numeric | ESPECIFICA_DET | Código de Específica nivel 2. Identifica el detalle del gasto.
ESPECIFICA_DET_NOMBRE | text | ESPECIFICA_DET_NOMBRE | Descripción de la específica detalle.
MONTO_PIA | numeric | MONTO_PIA | Monto asignado de Presupuesto Institucional de Apertura.
MONTO_PIM | numeric | MONTO_PIM | Monto de Presupuesto Institucional Modificado.
MONTO_CERTIFICADO | numeric | MONTO_CERTIFICADO | Monto del presupuesto utilizado en fase Certificación, al nivel mostrado.
MONTO_COMPROMETIDO_ANUAL | numeric | MONTO_COMPROMETIDO_ANUAL | Monto del presupuesto utilizado en fase Compromiso anual, al nivel mostrado.
MONTO_COMPROMETIDO | numeric | MONTO_COMPROMETIDO | Monto del presupuesto utilizado en fase Compromiso mensual, al nivel mostrado.
MONTO_DEVENGADO | numeric | MONTO_DEVENGADO | Monto ejecutado como fase Devengado, al nivel mostrado.
MONTO_GIRADO | numeric | MONTO_GIRADO | Monto ejecutado como fase Girado, al nivel mostrado.
TIPO_ACT_PROY_NOMBRE | numeric | TIPO_ACT_PROY_NOMBRE | Nombre que indica si es proyecto o producto.

<!--EndFragment-->
</body>
</html>