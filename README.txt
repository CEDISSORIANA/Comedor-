Comedor - Sistema Web de Venta y Control de Boletos (Windows + SQLite)

Contenido:
- backend/ (Express + SQLite)
- frontend/ (React + Vite)
- backend/start_backend.bat  -> instala dependencias y ejecuta backend
- frontend/start_frontend.bat -> instala dependencias y ejecuta frontend
- backend/.env.example -> copia a .env y ajusta si necesitas
- backend/empleados_ejemplo.xlsx and .csv -> ejemplo de empleados

Credenciales admin por defecto:
  usuario: admin
  contraseña: secreto123
Header admin: x-admin-auth -> "admin:secreto123"

Instrucciones rápidas:
1. Abre PowerShell o CMD.
2. Backend:
   cd \ruta\a\comedor_system\backend
   ejecutar: start_backend.bat
3. Frontend (en otra ventana):
   cd \ruta\a\comedor_system\frontend
   ejecutar: start_frontend.bat
4. Abrir en navegador la URL que Vite muestra (ej. http://localhost:5173) y probar.

