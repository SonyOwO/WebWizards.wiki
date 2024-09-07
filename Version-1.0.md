### Descripción
La versión 1.0 marca el primer hito importante en el desarrollo de WebWizards. En esta versión, hemos completado el desarrollo de dos historias clave que establecen las bases para el funcionamiento del sistema:

## Historia de Usuario: Inicio de Sesión 
Implementación de un sistema de autenticación de usuarios, permitiendo que los usuarios inicien sesión en la plataforma de manera segura.
## Historia de Usuario: Interfaz/Menu del Sistema 
Desarrollo de la interfaz de usuario inicial y del menú del sistema, proporcionando una experiencia de usuario intuitiva y accesible para navegar por las funcionalidades principales de la plataforma.
Además, se ha llevado a cabo el desarrollo de un web service fundamental para el funcionamiento del sistema. Este web service sirve como el núcleo para manejar las solicitudes de inicio de sesión y gestionar la interacción entre la interfaz de usuario y la base de datos.

# app.js
const express = require('express');
const bodyParser = require('body-parser');
const fs = require('fs');
const path = require('path');
const session = require('express-session');

const app = express();
const port = 4000;

// Middleware
app.use(bodyParser.urlencoded({ extended: true }));
app.use(express.static(path.join(__dirname, 'views')));

// Configuración de la sesión
app.use(session({
    secret: 'your-secret-key',
    resave: false,
    saveUninitialized: true,
}));

// Ruta para la página de inicio
app.get('/', (req, res) => {
    if (req.session.username) {
        res.sendFile(path.join(__dirname, 'views', 'index.html'));
    } else {
        res.redirect('/login');
    }
});

// Ruta para la página de registro
app.get('/register', (req, res) => {
    res.sendFile(path.join(__dirname, 'views', 'register.html'));
});

// Ruta para el registro de usuario
app.post('/register', (req, res) => {
    const { username, password } = req.body;
    const usersFile = path.join(__dirname, 'usersession.json');

    fs.readFile(usersFile, (err, data) => {
        if (err) throw err;

        let users = JSON.parse(data);
        if (users.find(user => user.username === username)) {
            return res.send('El usuario ya existe.');
        }

        users.push({ username, password });
        fs.writeFile(usersFile, JSON.stringify(users, null, 2), (err) => {
            if (err) throw err;
            res.redirect('/login');
        });
    });
});

// Ruta para la página de inicio de sesión
app.get('/login', (req, res) => {
    res.sendFile(path.join(__dirname, 'views', 'login.html'));
});

// Ruta para el inicio de sesión
app.post('/login', (req, res) => {
    const { username, password } = req.body;
    const usersFile = path.join(__dirname, 'usersession.json');

    fs.readFile(usersFile, (err, data) => {
        if (err) throw err;

        let users = JSON.parse(data);
        const user = users.find(user => user.username === username && user.password === password);

        if (user) {
            req.session.username = username; // Guardar el nombre del usuario en la sesión
            res.redirect('/');
        } else {
            res.redirect('/login?error=1');
        }
    });
});

// Ruta para cerrar sesión
app.post('/logout', (req, res) => {
    req.session.destroy((err) => {
        if (err) throw err;
        res.redirect('/login');
    });
});

// Ruta para verificar la sesión del usuario
app.get('/check-session', (req, res) => {
    if (req.session.username) {
        res.json({ username: req.session.username });
    } else {
        res.json({ username: null });
    }
});

// Ruta para manejar la orden de envío
app.post('/submit-order', (req, res) => {
    const { recipient, address, package: packageDetails, deliveryDate, deliveryTime, deliveryOptions } = req.body;
    const ordersFile = path.join(__dirname, 'orders.json');

    fs.readFile(ordersFile, (err, data) => {
        if (err && err.code === 'ENOENT') {
            // Si el archivo no existe, inicializar un arreglo vacío
            data = JSON.stringify([]);
        } else if (err) {
            return res.status(500).send('Error al leer el archivo de órdenes.');
        }

        let orders = JSON.parse(data);
        const newOrder = {
            recipient,
            address,
            packageDetails,
            deliveryDate,
            deliveryTime,
            deliveryOptions,
            date: new Date()
        };
        orders.push(newOrder);

        fs.writeFile(ordersFile, JSON.stringify(orders, null, 2), (err) => {
            if (err) return res.status(500).send('Error al guardar la orden.');
            res.send('Orden de envío recibida.');
        });
    });
});

app.listen(port, () => {
    console.log(`Servidor corriendo en http://localhost:${port}`);
});


## login.html

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inicio de Sesión</title>
    <link rel="stylesheet" href="styles.css">
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #000;
            color: #fff;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }
        .login-container {
            background-color: #333;
            padding: 20px;
            border-radius: 8px;
            width: 100%;
            max-width: 400px;
            text-align: center;
        }
        h1 {
            margin-top: 0;
            color: #fff;
        }
        label {
            display: block;
            margin-bottom: 8px;
            color: #fff;
        }
        input[type="text"], input[type="password"] {
            width: calc(100% - 20px);
            padding: 10px;
            margin-bottom: 20px;
            border: 1px solid #ccc;
            border-radius: 4px;
            background-color: #444;
            color: #fff;
        }
        button {
            background-color: #00f;
            border: none;
            color: #fff;
            padding: 10px 20px;
            border-radius: 4px;
            cursor: pointer;
        }
        button:hover {
            background-color: #0056b3;
        }
        .link {
            display: block;
            margin-top: 10px;
            color: #00f;
            text-decoration: none;
        }
        .link:hover {
            text-decoration: underline;
        }
        .error-message {
            color: red;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <div class="login-container">
        <h1>Inicio de Sesión</h1>
        <form action="/login" method="post">
            <label for="username">Nombre de Usuario:</label>
            <input type="text" id="username" name="username" required>
            <br>
            <label for="password">Contraseña:</label>
            <input type="password" id="password" name="password" required>
            <br>
            <button type="submit">Iniciar Sesión</button>
        </form>
        <p><a href="/" class="link">Volver al Inicio</a></p>
        <p id="error-message" class="error-message"></p>
        <script>
            const params = new URLSearchParams(window.location.search);
            const error = params.get('error');
            if (error) {
                document.getElementById('error-message').textContent = 'Credenciales incorrectas.';
            }
        </script>
    </div>
</body>
</html>