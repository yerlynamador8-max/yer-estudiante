# Yer Estudiantes

Mi aplicación usa React, TypeScript y Bootstrap. En el panel puedo iniciar sesión, ver el listado, buscar por ID, registrar usuarios, editar su información y eliminarlos con confirmación. Los datos se guardan en SQL Server mediante API.Yer.

## Cómo la ejecuto

1. Instalo Node.js 24 y abro la carpeta que tiene `package.json`.
2. Sigo el README de API.Yer para iniciar la API local en el puerto 5081.
3. En PowerShell ejecuto:

   ```powershell
   npm.cmd ci
   npm.cmd run dev
   ```

4. Abro el enlace que aparece junto a `Local:`.

En el formulario de usuarios reviso los campos obligatorios y muestro el resultado de cada operación. Si la API no responde, aparece un aviso de conexión.

## Publicación

La compilación de Vercel usa la API de Somee en https://apiuisil-yer.somee.com/alumnos/api/. En desarrollo uso http://localhost:5081/api/. Si necesito otra dirección, configuro `VITE_API_URL` antes de iniciar o compilar.
