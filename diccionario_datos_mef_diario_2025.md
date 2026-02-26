<html>
<body>
<!--StartFragment-->
Columna | Tipo | Etiqueta | Descripción
-- | -- | -- | --
ANO_EJE | Numérico | ANO_EJE | Año de ejecución del presupuesto.
MES_EJE | Numérico | MES_EJE | Mes de ejecución del presupuesto.
NIVEL_GOBIERNO | Carácter | NIVEL_GOBIERNO | Código (letra) que identifica el Nivel de Gobierno: E, R, M; para Nacional, Regionales y Locales, respectivamente.
NIVEL_GOBIERNO_NOMBRE | Carácter | NIVEL_GOBIERNO_NOMBRE | Descripción de Nivel de Gobierno: Nacional, Regionales, Locales.
SECTOR | Carácter | SECTOR | Código de Sector al que pertenece la Entidad.
SECTOR_NOMBRE | Carácter | SECTOR_NOMBRE | Descripción de código del Sector al que pertenece la Entidad.
PLIEGO | Carácter | PLIEGO | Código de Pliego al que pertenece la Entidad.
PLIEGO_NOMBRE | Carácter | PLIEGO_NOMBRE | Descripción de código del Pliego al que pertenece la Entidad.
SEC_EJEC | Carácter | SEC_EJEC | Código que identifica a una Entidad.
EJECUTORA | Carácter | EJECUTORA | Código de la cadena institucional que identifica a una Entidad.
EJECUTORA_NOMBRE | Carácter | EJECUTORA_NOMBRE | Nombre de la Entidad.
DEPARTAMENTO_EJECUTORA | Carácter | DEPARTAMENTO_EJECUTORA | Código de departamento donde se ubica la Entidad.
DEPARTAMENTO_EJECUTORA_NOMBRE | Carácter | DEPARTAMENTO_EJECUTORA_NOMBRE | Nombre de departamento donde se ubica la Entidad.
PROVINCIA_EJECUTORA | Carácter | PROVINCIA_EJECUTORA | Código de provincia del departamento donde se ubica la Entidad.
PROVINCIA_EJECUTORA_NOMBRE | Carácter | PROVINCIA_EJECUTORA_NOMBRE | Nombre de provincia del departamento donde se ubica la Entidad.
DISTRITO_EJECUTORA | Carácter | DISTRITO_EJECUTORA | Código de distrito de la provincia del departamento donde se ubica la Entidad.
DISTRITO_EJECUTORA_NOMBRE | Carácter | DISTRITO_EJECUTORA_NOMBRE | Nombre de distrito de la provincia del departamento donde se ubica la Entidad.
SEC_FUNC | Numérico | SEC_FUNC | Código de meta.
PROGRAMA_PPTO | Numérico | PROGRAMA_PPTO | Código de Programa Presupuestal.
PROGRAMA_PPTO_NOMBRE | Carácter | PROGRAMA_PPTO_NOMBRE | Descripción del Programa Presupuestal.
TIPO_ACT_PROY | Numérico | TIPO_ACT_PROY | Código que muestra si es proyecto o producto.
TIPO_ACT_PROY_NOMBRE | Numérico | TIPO_ACT_PROY_NOMBRE | Nombre que indica si es proyecto o producto.
PRODUCTO_PROYECTO | Numérico | PRODUCTO_PROYECTO | Código que identifica a un proyecto o producto.
PRODUCTO_PROYECTO_NOMBRE | Carácter | PRODUCTO_PROYECTO_NOMBRE | Descripción de un proyecto o producto.
ACTIVIDAD_ACCION_OBRA | Numérico | ACTIVIDAD_ACCION_OBRA | Código que identifica a una Actividad/Acción de inversioón u obra.
ACTIVIDAD_ACCION_OBRA_NOMBRE | Carácter | ACTIVIDAD_ACCION_OBRA_NOMBRE | Descripción de una Actividad/Acción de inversión u obra.
FUNCION | Carácter | FUNCION | Código de Función.
FUNCION_NOMBRE | Carácter | FUNCION_NOMBRE | Corresponde al nivel máximo de agregación de las acciones a tomar, orientadas a la ejecución de un determinado tema.
DIVISION_FUNCIONAL | Carácter | DIVISION_FUNCIONAL | Código de División Funcional.
DIVISION_FUNCIONAL_NOMBRE | Carácter | DIVISION_FUNCIONAL_NOMBRE | Corresponde al nivel de agregación de las acciones a tomar, orientadas a la ejecución de un determinado tema.
GRUPO_FUNCIONAL | Carácter | GRUPO_FUNCIONAL | Código de Grupo Funcional.
GRUPO_FUNCIONAL_NOMBRE | Carácter | GRUPO_FUNCIONAL_NOMBRE | Corresponde al tercer nivel de agregación de las acciones a tomar, orientadas a la ejecución de un determinado tema.
META | Carácter | META | Secuencial que se incrementará desde ''00001'' en adelante cada vez que exista para diferentes metas (sec_func) la misma combinación: Función + División Funcional + Grupo Funcional + Producto/Proyecto + Act/AccInv/Obra. Lo diferenciará la Finalidad.
FINALIDAD | Carácter | FINALIDAD | Código de Finalidad.
META_NOMBRE | Carácter | META_NOMBRE | Descripción de la Finalidad.
DEPARTAMENTO_META | Carácter | DEPARTAMENTO_META | Código de Departamento del Ubigeo de la meta.
DEPARTAMENTO_META_NOMBRE | Carácter | DEPARTAMENTO_META_NOMBRE | Nombre del departamento del Ubigeo de la meta.
FUENTE_FINANCIAMIENTO | Carácter | FUENTE_FINANCIAMIENTO | Código de la Fuente de Financimiento que agrupa a uno o más Rubros.
FUENTE_FINANCIAMIENTO_NOMBRE | Carácter | FUENTE_FINANCIAMIENTO_NOMBRE | Descripción de la Fuente de Financiamiento.
RUBRO | Carácter | RUBRO | Código del Rubro que puede utilizar la Entidad.
RUBRO_NOMBRE | Carácter | RUBRO_NOMBRE | Descripción del Rubro.
TIPO_RECURSO | Carácter | TIPO_RECURSO | Código del Tipo de Recurso.
TIPO_RECURSO_NOMBRE | Carácter | TIPO_RECURSO_NOMBRE | Descripción del Tipo de Recurso.
CATEGORIA_GASTO | Numérico | CATEGORIA_GASTO | Código de la Categoria de Gasto.
CATEGORIA_GASTO_NOMBRE | Carácter | CATEGORIA_GASTO_NOMBRE | Descripción de la Categoría de Gasto.
TIPO_TRANSACCION | Numérico | TIPO_TRANSACCION | Número que identifica si es Gasto (2) o Ingreso (1). Para este reporte, siempre se presentará el número 2.
GENERICA | Numérico | GENERICA | Mayor nivel de agregación de los clasificadores de gasto.
GENERICA_NOMBRE | Carácter | GENERICA_NOMBRE | Descripción de la Genérica.
SUBGENERICA | Numérico | SUBGENERICA | Es el nivel intermedio de agregación (subgenérica nivel 1) de los clasificadores de gasto.
SUBGENERICA_NOMBRE | Carácter | SUBGENERICA_NOMBRE | Descripción de la subgenérica.
SUBGENERICA_DET | Numérico | SUBGENERICA_DET | Es el nivel intermedio de agregación (subgenérica nivel 2) de los clasificadores de gasto.
SUBGENERICA_DET_NOMBRE | Carácter | SUBGENERICA_DET_NOMBRE | Descripción de la subgenérica detalle.
ESPECIFICA | Numérico | ESPECIFICA | Código de Específica nivel 1. Identifica el detalle del gasto.
ESPECIFICA_NOMBRE | Carácter | ESPECIFICA_NOMBRE | Descripción de la específica.
ESPECIFICA_DET | Numérico | ESPECIFICA_DET | Código de Específica nivel 2. Identifica el detalle del gasto.
ESPECIFICA_DET_NOMBRE | Carácter | ESPECIFICA_DET_NOMBRE | Descripción de la específica detalle.
MONTO_PIA | Numérico | MONTO_PIA | Monto asignado de Presupuesto Institucional de Apertura.
MONTO_PIM | Numérico | MONTO_PIM | Monto de Presupuesto Institucional Modificado.
MONTO_CERTIFICADO | Numérico | MONTO_CERTIFICADO | Monto del presupuesto utilizado en fase Certificación, al nivel mostrado.
MONTO_COMPROMETIDO_ANUAL | Numérico | MONTO_COMPROMETIDO_ANUAL | Monto del presupuesto utilizado en fase Compromiso anual, al nivel mostrado.
MONTO_COMPROMETIDO | Numérico | MONTO_COMPROMETIDO | Monto del presupuesto utilizado en fase Compromiso mensual, al nivel mostrado.
MONTO_DEVENGADO | Numérico | MONTO_DEVENGADO | Monto ejecutado como fase Devengado, al nivel mostrado.
MONTO_GIRADO | Numérico | MONTO_GIRADO | Monto ejecutado como fase Girado, al nivel mostrado.

<!--EndFragment-->
</body>
</html>