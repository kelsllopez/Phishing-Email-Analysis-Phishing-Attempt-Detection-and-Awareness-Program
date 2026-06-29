# 🎣 Phishing Email Analysis: Detección de Intentos de Phishing y Programa de Concienciación

> Proyecto educativo enfocado en el análisis de registros de correo electrónico para detectar intentos de phishing, identificar patrones de ataque y diseñar un programa de capacitación para fortalecer la seguridad de los empleados dentro de una empresa minorista.

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Blue)
![Phishing](https://img.shields.io/badge/Phishing-Detection-red)
![Email Security](https://img.shields.io/badge/Email-Security-orange)
![SOC](https://img.shields.io/badge/SOC-Blue%20Team-success)
![Security Awareness](https://img.shields.io/badge/Security-Awareness-blueviolet)

---

# 📖 Descripción

El phishing continúa siendo una de las amenazas más frecuentes y efectivas en el ámbito de la ciberseguridad. Los atacantes utilizan correos electrónicos fraudulentos para engañar a los usuarios y obtener credenciales, información confidencial o instalar software malicioso.

En este proyecto se realiza un análisis simulado de los registros de correo electrónico correspondientes al último mes dentro de una empresa del sector minorista. El objetivo es identificar posibles intentos de phishing, reconocer patrones comunes utilizados por los atacantes y proponer un módulo de capacitación que permita a los empleados detectar y reportar estas amenazas de manera efectiva.

---

# 🎯 Objetivos

- Analizar registros de correo electrónico.
- Detectar posibles campañas de phishing.
- Identificar patrones característicos utilizados por atacantes.
- Clasificar los correos según su nivel de riesgo.
- Diseñar un programa de capacitación para empleados.
- Fortalecer la cultura de seguridad dentro de la organización.

---

# 📬 ¿Qué es el Phishing?

El phishing es un ataque de ingeniería social en el que un ciberdelincuente intenta engañar a un usuario para que entregue información sensible como:

- Credenciales de acceso.
- Información bancaria.
- Datos personales.
- Información corporativa.
- Códigos MFA.

Normalmente el ataque llega mediante un correo electrónico que aparenta provenir de una empresa legítima.

---

# 🔍 Indicadores de un Correo de Phishing

Durante el análisis de los registros se deben buscar características como:

- Remitentes desconocidos.
- Dominios similares al original.
- Errores ortográficos o gramaticales.
- Mensajes con tono urgente.
- Solicitudes de información confidencial.
- Enlaces sospechosos.
- Archivos adjuntos inesperados.
- Mensajes demasiado buenos para ser verdad.

---

# 🚨 Clasificación de Riesgo

## 🟢 Riesgo Bajo

Correos que presentan pequeñas anomalías pero no representan una amenaza inmediata.

### Ejemplos

- Correos con errores menores.
- Remitentes poco conocidos.
- Publicidad no solicitada.

### Acción

- Registrar el evento.
- Continuar monitoreando.

---

## 🟡 Riesgo Medio

Correos con características sospechosas que requieren revisión adicional.

### Ejemplos

- Solicitudes inesperadas.
- Enlaces acortados.
- Archivos adjuntos desconocidos.
- Dominios similares al oficial.

### Acción

- Verificar la autenticidad del remitente.
- Analizar enlaces.
- Escanear archivos adjuntos.
- Consultar con el equipo de TI.

---

## 🔴 Riesgo Alto

Correos con alta probabilidad de formar parte de una campaña de phishing.

### Ejemplos

- Solicitud de cambio de contraseña.
- Facturas falsas.
- Premios inexistentes.
- Solicitudes de datos bancarios.
- Notificaciones falsas de Microsoft, Google o bancos.
- Archivos Office con macros.
- Enlaces hacia páginas de inicio de sesión falsas.

### Acción Recomendada

- Bloquear el correo.
- Aislar los archivos adjuntos.
- Reportar inmediatamente al equipo SOC.
- Revisar los Indicadores de Compromiso (IoC).
- Actualizar filtros antispam.
- Notificar a los usuarios afectados.

---

# 📊 Patrones Comunes Detectados

Los intentos de phishing suelen compartir las siguientes características:

| Patrón | Riesgo |
|---------|---------|
| Dominios similares al oficial | Alto |
| Errores ortográficos | Medio |
| Mensajes urgentes | Alto |
| Solicitud de credenciales | Alto |
| Enlaces acortados | Medio |
| Archivos ZIP o RAR | Alto |
| Documentos con macros | Alto |
| Suplantación de identidad (Spoofing) | Crítico |

---

# 🎓 Programa de Capacitación para Empleados

## Objetivo

Capacitar a los empleados para reconocer y reportar intentos de phishing antes de que comprometan la seguridad de la organización.

---

## Módulo 1: Introducción al Phishing

- ¿Qué es el phishing?
- Tipos de phishing.
- Casos reales.

---

## Módulo 2: Cómo Identificar un Correo Fraudulento

- Revisar el remitente.
- Analizar enlaces antes de hacer clic.
- Verificar dominios.
- Detectar errores ortográficos.
- Identificar mensajes de urgencia.

---

## Módulo 3: Buenas Prácticas

- Nunca compartir contraseñas.
- Confirmar solicitudes sensibles.
- No abrir archivos sospechosos.
- Reportar correos al equipo de seguridad.
- Utilizar MFA.

---

## Módulo 4: Simulación de Ataques

- Correos simulados.
- Evaluación de usuarios.
- Retroalimentación.
- Recomendaciones de mejora.

---

# 🛡️ Recomendaciones

Después del análisis se recomienda:

- Implementar autenticación multifactor (MFA).
- Configurar SPF.
- Configurar DKIM.
- Configurar DMARC.
- Actualizar filtros antispam.
- Capacitar a los empleados periódicamente.
- Realizar campañas de phishing simulado.
- Monitorear continuamente el correo electrónico.

---

# 📈 Flujo del Análisis

```text
Correos Electrónicos
        │
        ▼
Análisis de Registros
        │
        ▼
Identificación de Patrones
        │
        ▼
Clasificación del Riesgo
        │
        ▼
Respuesta
        │
        ▼
Capacitación
        │
        ▼
Mejora Continua
```

---

# 🛠️ Herramientas Relacionadas

- Microsoft Defender for Office 365
- Google Workspace Security
- Proofpoint
- Mimecast
- Cisco Secure Email
- Microsoft Sentinel
- Splunk
- Wazuh
- Elastic Stack (ELK)
- VirusTotal

---

# 📚 Conceptos Clave

- Phishing
- Spear Phishing
- Business Email Compromise (BEC)
- Ingeniería Social
- Email Security
- Security Awareness
- Threat Intelligence
- Incident Response
- Indicators of Compromise (IoC)
- SOC Analyst
- Blue Team

---

# 🎯 Beneficios de Este Proyecto

Este proyecto permite comprender:

- Cómo identificar correos electrónicos maliciosos.
- Qué patrones utilizan los atacantes.
- Cómo clasificar el nivel de riesgo.
- Cómo responder ante intentos de phishing.
- Cómo diseñar un programa efectivo de concienciación para empleados.

---

# 🎯 Conclusión

El phishing sigue siendo una de las amenazas más exitosas debido a que explota el factor humano. La combinación de herramientas de seguridad, monitoreo continuo y capacitación de los empleados constituye una de las mejores estrategias para reducir el riesgo de compromiso.

Fomentar una cultura de seguridad dentro de la organización permite que cada empleado se convierta en una primera línea de defensa frente a ataques de ingeniería social.

---

# 👨‍💻 Autor

Proyecto desarrollado con fines educativos para fortalecer conocimientos en:

- Ciberseguridad
- SOC Analyst
- Blue Team
- Ingeniería Social
- Seguridad del Correo Electrónico
- Security Awareness

---

## ⭐ Si este proyecto te resultó útil

Si este repositorio te ayudó a comprender mejor cómo detectar intentos de phishing y fortalecer la concienciación en seguridad, considera dejar una **⭐ Star** y compartirlo con otros estudiantes y profesionales de ciberseguridad.
