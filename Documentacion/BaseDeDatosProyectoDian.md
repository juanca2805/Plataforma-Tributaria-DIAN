\-- =====================================================================

\-- Plataforma Inteligente para la Gestión de Declaraciones Tributarias

\-- Script de creación de base de datos - PostgreSQL

\-- =====================================================================

\-- Convenciones:

\-- - snake_case para nombres de tablas y columnas

\-- - PK: id (BIGSERIAL / UUID donde aplica trazabilidad de archivos)

\-- - Auditoría: created_at, updated_at, created_by, updated_by

\-- - Soft delete: deleted_at (NULL = activo)

\-- =====================================================================

\-- ---------------------------------------------------------------------

\-- EXTENSIONES

\-- ---------------------------------------------------------------------

CREATE EXTENSION IF NOT EXISTS "pgcrypto"; -- gen_random_uuid()

CREATE EXTENSION IF NOT EXISTS "pg_trgm"; -- búsquedas por texto (nombres, NIT, etc.)

\-- ---------------------------------------------------------------------

\-- ENUMS

\-- ---------------------------------------------------------------------

CREATE TYPE rol_usuario AS ENUM ('ADMIN', 'CONTADOR', 'CLIENTE');

CREATE TYPE estado_usuario AS ENUM ('ACTIVO', 'INACTIVO', 'BLOQUEADO', 'PENDIENTE_VERIFICACION');

CREATE TYPE estado_suscripcion AS ENUM ('ACTIVA', 'VENCIDA', 'CANCELADA', 'EN_PRUEBA');

CREATE TYPE tipo_persona AS ENUM ('NATURAL', 'JURIDICA');

CREATE TYPE estado_documento AS ENUM (

'CARGADO', -- recién subido, pendiente de análisis IA

'EN_ANALISIS', -- IA procesando

'CLASIFICADO', -- IA determinó el tipo de documento

'VALIDADO', -- validado por reglas/contador

'RECHAZADO', -- inconsistente / inválido

'REEMPLAZADO' -- fue sustituido por una nueva versión

);

CREATE TYPE origen_carga AS ENUM ('WEB', 'MOVIL', 'CORREO', 'API');

CREATE TYPE estado_checklist_item AS ENUM ('PENDIENTE', 'RECIBIDO', 'VALIDADO', 'RECHAZADO', 'NO_APLICA');

CREATE TYPE estado_declaracion AS ENUM (

'CREADA',

'RECOLECCION_DOCUMENTOS',

'EXPEDIENTE_COMPLETO',

'EN_ANALISIS_TRIBUTARIO',

'EN_REVISION_CONTADOR',

'AJUSTADA',

'FINALIZADA',

'PRESENTADA',

'ANULADA'

);

CREATE TYPE tipo_notificacion AS ENUM (

'DOCUMENTO_PENDIENTE',

'DOCUMENTO_RECHAZADO',

'CHECKLIST_ACTUALIZADO',

'DECLARACION_LISTA',

'CAMBIO_ESTADO',

'RECORDATORIO',

'SISTEMA'

);

CREATE TYPE canal_notificacion AS ENUM ('EMAIL', 'PUSH', 'SMS', 'IN_APP');

CREATE TYPE accion_auditoria AS ENUM (

'CREAR', 'ACTUALIZAR', 'ELIMINAR', 'CARGAR_DOCUMENTO', 'APROBAR',

'RECHAZAR', 'DESCARGAR', 'LOGIN', 'LOGOUT', 'CAMBIO_ESTADO'

);

\-- =====================================================================

\-- 1. GESTIÓN DE FIRMAS, USUARIOS Y AUTENTICACIÓN

\-- =====================================================================

\-- Firma / despacho contable (tenant). Soporta modelo SaaS multi-cliente.

CREATE TABLE firmas_contables (

id BIGSERIAL PRIMARY KEY,

nombre_comercial VARCHAR(150) NOT NULL,

nit VARCHAR(20) UNIQUE,

email_contacto VARCHAR(150),

telefono VARCHAR(30),

plan_suscripcion VARCHAR(50) NOT NULL DEFAULT 'BASICO',

estado_suscripcion estado_suscripcion NOT NULL DEFAULT 'EN_PRUEBA',

fecha_inicio_plan DATE,

fecha_fin_plan DATE,

max_clientes INTEGER DEFAULT 50,

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

deleted_at TIMESTAMPTZ

);

\-- Usuarios del sistema (Admin, Contador, Cliente)

CREATE TABLE usuarios (

id BIGSERIAL PRIMARY KEY,

firma_contable_id BIGINT REFERENCES firmas_contables(id) ON DELETE SET NULL,

rol rol_usuario NOT NULL,

nombre_completo VARCHAR(150) NOT NULL,

tipo_documento_id VARCHAR(20) NOT NULL DEFAULT 'CC', -- CC, CE, NIT, Pasaporte

numero_documento VARCHAR(20) NOT NULL,

email VARCHAR(150) NOT NULL UNIQUE,

telefono VARCHAR(30),

password_hash VARCHAR(255) NOT NULL,

estado estado_usuario NOT NULL DEFAULT 'PENDIENTE_VERIFICACION',

mfa_habilitado BOOLEAN NOT NULL DEFAULT FALSE,

ultimo_login TIMESTAMPTZ,

creado_por_usuario_id BIGINT REFERENCES usuarios(id), -- el contador que creó al cliente

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

deleted_at TIMESTAMPTZ,

CONSTRAINT uq_usuarios_num_doc UNIQUE (tipo_documento_id, numero_documento)

);

CREATE INDEX idx_usuarios_firma ON usuarios(firma_contable_id);

CREATE INDEX idx_usuarios_rol ON usuarios(rol);

CREATE INDEX idx_usuarios_email_trgm ON usuarios USING gin (email gin_trgm_ops);

\-- Tokens de sesión / refresh tokens (para JWT)

CREATE TABLE sesiones_usuario (

id BIGSERIAL PRIMARY KEY,

usuario_id BIGINT NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,

refresh_token_hash VARCHAR(255) NOT NULL,

ip_origen INET,

user_agent TEXT,

expira_en TIMESTAMPTZ NOT NULL,

revocado BOOLEAN NOT NULL DEFAULT FALSE,

created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

CREATE INDEX idx_sesiones_usuario ON sesiones_usuario(usuario_id);

\-- Relación Contador -> Cliente (un contador administra varios clientes;

\-- un cliente podría, a futuro, tener más de un contador)

CREATE TABLE contador_cliente (

id BIGSERIAL PRIMARY KEY,

contador_id BIGINT NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,

cliente_id BIGINT NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,

activo BOOLEAN NOT NULL DEFAULT TRUE,

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

CONSTRAINT uq_contador_cliente UNIQUE (contador_id, cliente_id)

);

\-- Datos tributarios/perfil extendido del cliente (contribuyente)

CREATE TABLE perfiles_cliente (

id BIGSERIAL PRIMARY KEY,

usuario_id BIGINT NOT NULL UNIQUE REFERENCES usuarios(id) ON DELETE CASCADE,

tipo_persona tipo_persona NOT NULL DEFAULT 'NATURAL',

nit_o_cc VARCHAR(20) NOT NULL,

direccion VARCHAR(200),

ciudad VARCHAR(100),

actividad_economica VARCHAR(150),

regimen_tributario VARCHAR(100),

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

updated_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

\-- =====================================================================

\-- 2. TIPOS DE DOCUMENTO Y REGLAS (parametrización, requerida por IA/checklist)

\-- =====================================================================

\-- Catálogo maestro de tipos de documento tributario (certificados, soportes, etc.)

CREATE TABLE tipos_documento (

id BIGSERIAL PRIMARY KEY,

codigo VARCHAR(50) NOT NULL UNIQUE, -- ej: CERT_INGRESOS_LABORALES

nombre VARCHAR(150) NOT NULL,

descripcion TEXT,

obligatorio_default BOOLEAN NOT NULL DEFAULT TRUE,

activo BOOLEAN NOT NULL DEFAULT TRUE,

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

updated_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

\-- Reglas de negocio/normativa DIAN vigentes por año gravable

\-- (permite versionar cambios normativos sin tocar código)

CREATE TABLE reglas_tributarias (

id BIGSERIAL PRIMARY KEY,

anio_gravable SMALLINT NOT NULL,

codigo_regla VARCHAR(80) NOT NULL, -- ej: UVT_VALOR, TOPE_INGRESOS_DECLARAR

descripcion TEXT,

valor NUMERIC(18,4),

valor_json JSONB, -- reglas más complejas (tablas de tarifas, rangos)

vigente_desde DATE NOT NULL,

vigente_hasta DATE,

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

CONSTRAINT uq_regla_anio_codigo UNIQUE (anio_gravable, codigo_regla)

);

\-- Documentos requeridos según reglas (qué tipos de documento aplican por año/tipo de contribuyente)

CREATE TABLE requisitos_documentales (

id BIGSERIAL PRIMARY KEY,

anio_gravable SMALLINT NOT NULL,

tipo_persona tipo_persona NOT NULL DEFAULT 'NATURAL',

tipo_documento_id BIGINT NOT NULL REFERENCES tipos_documento(id),

obligatorio BOOLEAN NOT NULL DEFAULT TRUE,

condicion_json JSONB, -- ej: {"ingresos_mayores_a": 50000000}

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

CONSTRAINT uq_requisito UNIQUE (anio_gravable, tipo_persona, tipo_documento_id)

);

\-- =====================================================================

\-- 3. DECLARACIONES TRIBUTARIAS (expediente principal)

\-- =====================================================================

CREATE TABLE declaraciones (

id BIGSERIAL PRIMARY KEY,

cliente_id BIGINT NOT NULL REFERENCES usuarios(id),

contador_id BIGINT NOT NULL REFERENCES usuarios(id),

firma_contable_id BIGINT REFERENCES firmas_contables(id),

anio_gravable SMALLINT NOT NULL,

tipo_declaracion VARCHAR(50) NOT NULL DEFAULT 'RENTA_PERSONA_NATURAL',

estado estado_declaracion NOT NULL DEFAULT 'CREADA',

porcentaje_completitud NUMERIC(5,2) NOT NULL DEFAULT 0.00,

fecha_limite_dian DATE,

observaciones TEXT,

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

deleted_at TIMESTAMPTZ,

CONSTRAINT uq_declaracion_cliente_anio UNIQUE (cliente_id, anio_gravable, tipo_declaracion)

);

CREATE INDEX idx_declaraciones_cliente ON declaraciones(cliente_id);

CREATE INDEX idx_declaraciones_contador ON declaraciones(contador_id);

CREATE INDEX idx_declaraciones_estado ON declaraciones(estado);

\-- Historial de cambios de estado de una declaración (trazabilidad del proceso)

CREATE TABLE declaraciones_historial_estado (

id BIGSERIAL PRIMARY KEY,

declaracion_id BIGINT NOT NULL REFERENCES declaraciones(id) ON DELETE CASCADE,

estado_anterior estado_declaracion,

estado_nuevo estado_declaracion NOT NULL,

usuario_id BIGINT REFERENCES usuarios(id),

comentario TEXT,

created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

CREATE INDEX idx_hist_estado_declaracion ON declaraciones_historial_estado(declaracion_id);

\-- =====================================================================

\-- 4. DOCUMENTOS Y ANÁLISIS DE IA

\-- =====================================================================

\-- Documentos cargados por el cliente, asociados a una declaración

CREATE TABLE documentos (

id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

declaracion_id BIGINT NOT NULL REFERENCES declaraciones(id) ON DELETE CASCADE,

cliente_id BIGINT NOT NULL REFERENCES usuarios(id),

tipo_documento_id BIGINT REFERENCES tipos_documento(id), -- puede ser NULL hasta que IA lo clasifique

tipo_documento_sugerido_ia BIGINT REFERENCES tipos_documento(id),

nombre_archivo VARCHAR(255) NOT NULL,

extension VARCHAR(10) NOT NULL,

tamano_bytes BIGINT NOT NULL,

hash_sha256 VARCHAR(64) NOT NULL,

ruta_almacenamiento TEXT NOT NULL, -- ruta/key en storage en la nube (S3, Azure Blob, etc.)

origen_carga origen_carga NOT NULL DEFAULT 'WEB',

estado estado_documento NOT NULL DEFAULT 'CARGADO',

version INTEGER NOT NULL DEFAULT 1,

documento_reemplazado_id UUID REFERENCES documentos(id),

confianza_clasificacion_ia NUMERIC(5,2), -- % de confianza de la IA (0-100)

fecha_documento DATE, -- fecha del certificado/soporte (si aplica)

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

deleted_at TIMESTAMPTZ

);

CREATE INDEX idx_documentos_declaracion ON documentos(declaracion_id);

CREATE INDEX idx_documentos_cliente ON documentos(cliente_id);

CREATE INDEX idx_documentos_estado ON documentos(estado);

CREATE INDEX idx_documentos_tipo ON documentos(tipo_documento_id);

\-- Resultado del análisis/OCR/IA sobre un documento (puede reintentarse -> múltiples registros)

CREATE TABLE documentos_analisis_ia (

id BIGSERIAL PRIMARY KEY,

documento_id UUID NOT NULL REFERENCES documentos(id) ON DELETE CASCADE,

modelo_utilizado VARCHAR(100), -- ej: nombre/version del modelo OCR/IA

tipo_documento_detectado_id BIGINT REFERENCES tipos_documento(id),

confianza NUMERIC(5,2),

datos_extraidos JSONB NOT NULL DEFAULT '{}', -- NIT, ingresos, retenciones, fechas, nombres, etc.

inconsistencias JSONB, -- lista de observaciones/errores detectados

tiempo_procesamiento_ms INTEGER,

estado_proceso VARCHAR(30) NOT NULL DEFAULT 'COMPLETADO', -- COMPLETADO, ERROR, EN_PROCESO

mensaje_error TEXT,

created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

CREATE INDEX idx_analisis_documento ON documentos_analisis_ia(documento_id);

CREATE INDEX idx_analisis_datos_gin ON documentos_analisis_ia USING gin (datos_extraidos);

\-- =====================================================================

\-- 5. CHECKLIST DINÁMICO

\-- =====================================================================

\-- Un checklist por declaración; se recalcula/actualiza a medida que se cargan documentos

CREATE TABLE checklists (

id BIGSERIAL PRIMARY KEY,

declaracion_id BIGINT NOT NULL UNIQUE REFERENCES declaraciones(id) ON DELETE CASCADE,

porcentaje_completitud NUMERIC(5,2) NOT NULL DEFAULT 0.00,

ultima_actualizacion TIMESTAMPTZ NOT NULL DEFAULT now(),

created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

\-- Items del checklist: cada tipo de documento requerido para esa declaración

CREATE TABLE checklist_items (

id BIGSERIAL PRIMARY KEY,

checklist_id BIGINT NOT NULL REFERENCES checklists(id) ON DELETE CASCADE,

tipo_documento_id BIGINT NOT NULL REFERENCES tipos_documento(id),

documento_id UUID REFERENCES documentos(id), -- documento que satisface el item (si ya fue cargado)

obligatorio BOOLEAN NOT NULL DEFAULT TRUE,

estado estado_checklist_item NOT NULL DEFAULT 'PENDIENTE',

observaciones TEXT,

updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

CONSTRAINT uq_checklist_item UNIQUE (checklist_id, tipo_documento_id)

);

CREATE INDEX idx_checklist_items_checklist ON checklist_items(checklist_id);

CREATE INDEX idx_checklist_items_estado ON checklist_items(estado);

\-- =====================================================================

\-- 6. ANÁLISIS TRIBUTARIO Y REPORTES

\-- =====================================================================

\-- Resultado del cálculo tributario (impuesto a pagar / saldo a favor)

CREATE TABLE analisis_tributarios (

id BIGSERIAL PRIMARY KEY,

declaracion_id BIGINT NOT NULL REFERENCES declaraciones(id) ON DELETE CASCADE,

total_ingresos NUMERIC(18,2),

total_retenciones NUMERIC(18,2),

total_deducciones NUMERIC(18,2),

total_patrimonio NUMERIC(18,2),

impuesto_calculado NUMERIC(18,2),

saldo_a_favor NUMERIC(18,2),

valor_a_pagar NUMERIC(18,2),

detalle_calculo JSONB, -- desglose completo del cálculo (renglones, cédulas, etc.)

version INTEGER NOT NULL DEFAULT 1, -- permite recalcular tras ajustes del contador

generado_por VARCHAR(20) NOT NULL DEFAULT 'IA', -- IA, CONTADOR

aprobado_por_usuario_id BIGINT REFERENCES usuarios(id),

aprobado_en TIMESTAMPTZ,

created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

CREATE INDEX idx_analisis_trib_declaracion ON analisis_tributarios(declaracion_id);

\-- Reportes/documentos finales generados (informe tributario, borrador de declaración, etc.)

CREATE TABLE reportes (

id BIGSERIAL PRIMARY KEY,

declaracion_id BIGINT NOT NULL REFERENCES declaraciones(id) ON DELETE CASCADE,

analisis_tributario_id BIGINT REFERENCES analisis_tributarios(id),

tipo_reporte VARCHAR(50) NOT NULL, -- INFORME_TRIBUTARIO, DECLARACION_FINAL, SOPORTE

formato VARCHAR(10) NOT NULL DEFAULT 'PDF',

ruta_almacenamiento TEXT NOT NULL,

generado_por_usuario_id BIGINT REFERENCES usuarios(id),

version INTEGER NOT NULL DEFAULT 1,

created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

CREATE INDEX idx_reportes_declaracion ON reportes(declaracion_id);

\-- Catálogo de conceptos tributarios (equivalentes a los conceptos de Información Exógena de la
\-- DIAN), con el renglón del Formulario 210 al que normalmente corresponden. RenglonDefault queda
\-- en NULL cuando el mismo concepto puede ir a distintos renglones según el tipo de renta del
\-- contribuyente (se decide por hallazgo, no aquí).

CREATE TABLE conceptos_tributarios (

id BIGSERIAL PRIMARY KEY,

codigo VARCHAR(50) NOT NULL UNIQUE,

nombre VARCHAR(200) NOT NULL,

categoria categoria_concepto NOT NULL,

renglon_default VARCHAR(10),

activo BOOLEAN NOT NULL DEFAULT TRUE,

created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

\-- Un dato tributario puntual extraído por IA de un documento (ingreso, retención, saldo
\-- patrimonial, etc.), análogo a una fila del reporte de Información Exógena de la DIAN: quién
\-- reportó, qué concepto, cuánto, y a qué renglón del Formulario 210 se sugiere llevarlo.
\-- incluir_en_declaracion permite al contador excluir un hallazgo duplicado o mal clasificado sin
\-- borrar el registro (queda como evidencia de lo que la IA extrajo originalmente).

CREATE TABLE documento_hallazgos (

id BIGSERIAL PRIMARY KEY,

analisis_ia_id BIGINT NOT NULL REFERENCES documentos_analisis_ia(id) ON DELETE CASCADE,

concepto_tributario_id BIGINT REFERENCES conceptos_tributarios(id),

entidad_reportante_nit VARCHAR(20),

entidad_reportante_nombre VARCHAR(200),

detalle TEXT NOT NULL,

valor NUMERIC(18,2) NOT NULL,

renglon_sugerido VARCHAR(10),

informacion_adicional TEXT, -- texto libre: número de cuenta, placa, matrícula, CUDS, etc.

incluir_en_declaracion BOOLEAN NOT NULL DEFAULT TRUE,

created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

CREATE INDEX idx_hallazgo_analisis ON documento_hallazgos(analisis_ia_id);

CREATE INDEX idx_hallazgo_concepto ON documento_hallazgos(concepto_tributario_id);

\-- Valor calculado para un renglón específico del Formulario 210, dentro de una versión de
\-- analisis_tributarios (una fila por renglón con valor distinto de cero). origen_detalle guarda,
\-- a modo de auditoría, los IDs de los documento_hallazgos que se sumaron para llegar a este valor
\-- en el momento del cálculo.

CREATE TABLE analisis_tributario_renglones (

id BIGSERIAL PRIMARY KEY,

analisis_tributario_id BIGINT NOT NULL REFERENCES analisis_tributarios(id) ON DELETE CASCADE,

renglon VARCHAR(10) NOT NULL,

valor NUMERIC(18,2) NOT NULL DEFAULT 0,

origen origen_valor NOT NULL DEFAULT 'IA', -- IA, MANUAL

origen_detalle JSONB,

created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

CONSTRAINT uq_analisis_renglon UNIQUE (analisis_tributario_id, renglon)

);

CREATE INDEX idx_renglon_analisis ON analisis_tributario_renglones(analisis_tributario_id);

\-- =====================================================================

\-- 7. NOTIFICACIONES

\-- =====================================================================

CREATE TABLE notificaciones (

id BIGSERIAL PRIMARY KEY,

usuario_id BIGINT NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,

declaracion_id BIGINT REFERENCES declaraciones(id) ON DELETE CASCADE,

tipo tipo_notificacion NOT NULL,

canal canal_notificacion NOT NULL DEFAULT 'IN_APP',

titulo VARCHAR(150) NOT NULL,

mensaje TEXT NOT NULL,

leido BOOLEAN NOT NULL DEFAULT FALSE,

leido_en TIMESTAMPTZ,

enviado_en TIMESTAMPTZ,

created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

CREATE INDEX idx_notificaciones_usuario ON notificaciones(usuario_id, leido);

\-- =====================================================================

\-- 8. AUDITORÍA Y TRAZABILIDAD (requisito de seguridad/trazabilidad)

\-- =====================================================================

CREATE TABLE auditoria_eventos (

id BIGSERIAL PRIMARY KEY,

usuario_id BIGINT REFERENCES usuarios(id),

accion accion_auditoria NOT NULL,

entidad VARCHAR(80) NOT NULL, -- ej: 'documentos', 'declaraciones'

entidad_id VARCHAR(80), -- se guarda como texto para soportar UUID o BIGINT

detalle_json JSONB,

ip_origen INET,

user_agent TEXT,

created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

CREATE INDEX idx_auditoria_usuario ON auditoria_eventos(usuario_id);

CREATE INDEX idx_auditoria_entidad ON auditoria_eventos(entidad, entidad_id);

CREATE INDEX idx_auditoria_created_at ON auditoria_eventos(created_at);

\-- =====================================================================

\-- 9. TRIGGERS DE ACTUALIZACIÓN AUTOMÁTICA (updated_at)

\-- =====================================================================

CREATE OR REPLACE FUNCTION fn_set_updated_at()

RETURNS TRIGGER AS $$

BEGIN

NEW.updated_at = now();

RETURN NEW;

END;

$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_usuarios_updated_at BEFORE UPDATE ON usuarios

FOR EACH ROW EXECUTE FUNCTION fn_set_updated_at();

CREATE TRIGGER trg_firmas_updated_at BEFORE UPDATE ON firmas_contables

FOR EACH ROW EXECUTE FUNCTION fn_set_updated_at();

CREATE TRIGGER trg_declaraciones_updated_at BEFORE UPDATE ON declaraciones

FOR EACH ROW EXECUTE FUNCTION fn_set_updated_at();

CREATE TRIGGER trg_documentos_updated_at BEFORE UPDATE ON documentos

FOR EACH ROW EXECUTE FUNCTION fn_set_updated_at();

CREATE TRIGGER trg_checklist_items_updated_at BEFORE UPDATE ON checklist_items

FOR EACH ROW EXECUTE FUNCTION fn_set_updated_at();

CREATE TRIGGER trg_perfiles_cliente_updated_at BEFORE UPDATE ON perfiles_cliente

FOR EACH ROW EXECUTE FUNCTION fn_set_updated_at();

\-- =====================================================================

\-- 10. DATOS SEMILLA (seed) BÁSICOS

\-- =====================================================================

INSERT INTO tipos_documento (codigo, nombre, descripcion, obligatorio_default) VALUES

('CERT_INGRESOS_LABORALES', 'Certificado de ingresos y retenciones laborales', 'Emitido por el empleador', TRUE),

('CERT_BANCARIO_RENDIMIENTOS', 'Certificado bancario de rendimientos financieros', 'Emitido por entidades financieras', TRUE),

('CERT_APORTES_PENSION_VOLUNTARIA', 'Certificado de aportes a pensión voluntaria', NULL, FALSE),

('CERT_MEDICINA_PREPAGADA', 'Certificado de pagos de medicina prepagada', NULL, FALSE),

('CERT_ICA_INDEPENDIENTE', 'Certificado de ingresos como independiente', NULL, FALSE),

('EXTRACTOS_BANCARIOS', 'Extractos bancarios del año gravable', NULL, TRUE),

('CERTIFICADO_PREDIAL', 'Certificado de impuesto predial (inmuebles)', NULL, FALSE),

('TARJETA_PROPIEDAD_VEHICULO', 'Tarjeta de propiedad de vehículos', NULL, FALSE),

('CERT_DEUDAS_HIPOTECARIAS', 'Certificado de intereses de crédito hipotecario', NULL, FALSE),

('DECLARACION_RENTA_ANTERIOR', 'Declaración de renta del año anterior', NULL, FALSE);

\-- Ejemplo de regla tributaria (UVT del año gravable, valor de referencia)

INSERT INTO reglas_tributarias (anio_gravable, codigo_regla, descripcion, valor, vigente_desde)

VALUES (2025, 'UVT_VALOR', 'Valor de la Unidad de Valor Tributario', 49799.00, '2025-01-01');

\-- =====================================================================

\-- FIN DEL SCRIPT

\-- =====================================================================