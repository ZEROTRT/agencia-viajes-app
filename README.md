# agencia-viajes-app
ESTE ES EL PROYECTO DEL SENA ANALISIS Y DESARROLLO DE SOFTAWARE FICHA299347 BASADO EN UN CUADEO DE VENTAS DE UNA AGENCIA DE VIAJES
#!/usr/bin/env bash
# create_and_push.sh
# Genera la estructura básica del proyecto "agencia-viajes-app" y crea un repo público en GitHub (owner: ZEROTRT).
# Requisitos en tu máquina:
#  - git
#  - gh (GitHub CLI) recomendado para crear el repo automáticamente y empujar
#  - node/npm (opcional si quieres instalar deps inmediatamente)
#
# Uso:
#   chmod +x create_and_push.sh
#   ./create_and_push.sh
#
# Puedes editar las variables OWNER/REPO más abajo si lo deseas.

set -euo pipefail

OWNER="ZEROTRT"
REPO="agencia-viajes-app"
DESCRIPTION="Aplicación multiusuario para agencia de viajes (Angular + Node/Express + PostgreSQL)"
PUBLIC="public"

echo ">> Generando estructura de proyecto en ./${REPO}_workspace ..."

WORKDIR="$(pwd)/${REPO}_workspace"
rm -rf "$WORKDIR"
mkdir -p "$WORKDIR"
cd "$WORKDIR"

# ---------- README ----------
cat > README.md <<'EOF'
# Agencia de Viajes — Aplicación Web (Angular + Node/Express + PostgreSQL)

Descripción
- Aplicación profesional multiusuario para una agencia de viajes.
- Roles: Administrador (control total) y Asesor (ventas propias).
- Autenticación JWT, panel con KPIs, gráficos y cálculo automático de comisiones (30%).

Estructura
- backend/ — API Node.js + Express + Sequelize (PostgreSQL)
- frontend/ — App Angular con Tailwind CSS y Chart.js

Requisitos
- Node.js >= 18
- npm o yarn
- PostgreSQL >= 12
- gh (GitHub CLI) recomendado para crear el repo automáticamente

Inicio rápido (desarrollo)

1. Backend
- Ir a backend/
- Copiar `.env.example` a `.env` y completar:
  - DATABASE_URL=postgres://USER:PASSWORD@HOST:PORT/DBNAME
  - JWT_SECRET=una_clave_larga
- Instalar dependencias:
  - npm install
- Crear la base de datos si no existe.
- Ejecutar script SQL (backend/db/init.sql) para crear tablas y seed admin:
  - psql $DATABASE_URL -f backend/db/init.sql
- Levantar el servidor:
  - npm run dev
- API por defecto en: http://localhost:4000

2. Frontend
- Ir a frontend/
- Ajustar environment con la URL del API
- Instalar dependencias:
  - npm install
- Levantar Angular:
  - npm start
- UI en: http://localhost:4200

Notas
- Habilitar TLS en producción.
- Integrar envío de emails reales (recuperación de contraseña).
- Añadir pruebas unitarias/e2e.
EOF

# ---------- .gitignore ----------
cat > .gitignore <<'EOF'
node_modules
dist
.env
frontend/dist
backend/node_modules
EOF

# ---------- Backend ----------
mkdir -p backend/db
mkdir -p backend/src/models
mkdir -p backend/src/controllers
mkdir -p backend/src/routes
mkdir -p backend/src/middleware

cat > backend/package.json <<'EOF'
{
  "name": "agencia-backend",
  "version": "1.0.0",
  "main": "src/app.js",
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js"
  },
  "dependencies": {
    "bcrypt": "^5.1.0",
    "body-parser": "^1.20.2",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "jsonwebtoken": "^9.0.0",
    "pg": "^8.11.0",
    "sequelize": "^6.32.1"
  },
  "devDependencies": {
    "nodemon": "^2.0.22"
  }
}
EOF

cat > backend/.env.example <<'EOF'
# Copia esto a .env y edítalo
DATABASE_URL=postgres://DB_USER:DB_PASS@localhost:5432/agencia_db
PORT=4000
JWT_SECRET=una_clave_muy_larga_y_secreta
JWT_EXPIRES_IN=1d
EOF

cat > backend/db/init.sql <<'EOF'
-- Esquema PostgreSQL básico y seed admin
CREATE TABLE IF NOT EXISTS "Users" (
  id SERIAL PRIMARY KEY,
  fullName VARCHAR(150) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL,
  password VARCHAR(200) NOT NULL,
  role VARCHAR(20) NOT NULL DEFAULT 'Asesor',
  avatar VARCHAR(300),
  createdAt TIMESTAMP DEFAULT NOW(),
  updatedAt TIMESTAMP DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS "Sales" (
  id SERIAL PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  description TEXT,
  amount NUMERIC(12,2) NOT NULL,
  date TIMESTAMP NOT NULL DEFAULT NOW(),
  type VARCHAR(50) DEFAULT 'Paquete',
  "userId" INTEGER REFERENCES "Users"(id) ON DELETE CASCADE,
  createdAt TIMESTAMP DEFAULT NOW(),
  updatedAt TIMESTAMP DEFAULT NOW()
);

-- Seed admin (rehash password localmente)
INSERT INTO "Users" (fullName, email, password, role)
VALUES ('Admin Principal', 'admin@agencia.com', '$2b$10$replace_with_bcrypt_hash', 'Administrador')
ON CONFLICT (email) DO NOTHING;
EOF

cat > backend/src/app.js <<'EOF'
const express = require('express');
const bodyParser = require('body-parser');
const cors = require('cors');
require('dotenv').config();
const { sequelize } = require('./models');
const authRoutes = require('./routes/auth');
const salesRoutes = require('./routes/sales');

const app = express();
app.use(cors());
app.use(bodyParser.json());

app.use('/api/auth', authRoutes);
app.use('/api/sales', salesRoutes);

// Health
app.get('/api/health', (req, res) => res.json({ ok: true }));

const PORT = process.env.PORT || 4000;
async function start() {
  try {
    await sequelize.authenticate();
    console.log('DB conectado');
    // await sequelize.sync({ alter: true }); // usar con cuidado
    app.listen(PORT, () => console.log(`Server en ${PORT}`));
  } catch (err) {
    console.error('Error iniciando', err);
    process.exit(1);
  }
}
start();
EOF

cat > backend/src/models/index.js <<'EOF'
const { Sequelize } = require('sequelize');
const sequelize = new Sequelize(process.env.DATABASE_URL, {
  dialect: 'postgres',
  logging: false
});
const User = require('./user')(sequelize);
const Sale = require('./sale')(sequelize);

User.hasMany(Sale, { foreignKey: 'userId' });
Sale.belongsTo(User, { foreignKey: 'userId' });

module.exports = { sequelize, User, Sale };
EOF

cat > backend/src/models/user.js <<'EOF'
const { DataTypes } = require('sequelize');
const bcrypt = require('bcrypt');

module.exports = (sequelize) => {
  const User = sequelize.define('User', {
    fullName: { type: DataTypes.STRING, allowNull: false },
    email: { type: DataTypes.STRING, allowNull: false, unique: true },
    password: { type: DataTypes.STRING, allowNull: false },
    role: { type: DataTypes.ENUM('Administrador', 'Asesor'), defaultValue: 'Asesor' },
    avatar: DataTypes.STRING
  }, {
    timestamps: true,
    hooks: {
      beforeCreate: async (user) => {
        if (user.password) {
          const salt = await bcrypt.genSalt(10);
          user.password = await bcrypt.hash(user.password, salt);
        }
      },
      beforeUpdate: async (user) => {
        if (user.changed('password')) {
          const salt = await bcrypt.genSalt(10);
          user.password = await bcrypt.hash(user.password, salt);
        }
      }
    }
  });

  User.prototype.comparePassword = function (password) {
    return bcrypt.compare(password, this.password);
  };

  return User;
};
EOF

cat > backend/src/models/sale.js <<'EOF'
const { DataTypes } = require('sequelize');

module.exports = (sequelize) => {
  const Sale = sequelize.define('Sale', {
    title: { type: DataTypes.STRING, allowNull: false },
    description: DataTypes.TEXT,
    amount: { type: DataTypes.DECIMAL(12,2), allowNull: false },
    date: { type: DataTypes.DATE, allowNull: false, defaultValue: DataTypes.NOW },
    type: { type: DataTypes.STRING, defaultValue: 'Paquete' }
  }, { timestamps: true });

  // commission virtual getter computed at runtime (30%)
  Sale.prototype.commission = function () {
    return (parseFloat(this.amount) * 0.3).toFixed(2);
  };

  return Sale;
};
EOF

cat > backend/src/routes/auth.js <<'EOF'
const express = require('express');
const router = express.Router();
const { register, login, me } = require('../controllers/authController');
const { authenticate } = require('../middleware/auth');

router.post('/register', register);
router.post('/login', login);
router.get('/me', authenticate, me);

// TODO: forgot-password, reset-password

module.exports = router;
EOF

cat > backend/src/controllers/authController.js <<'EOF'
const { User } = require('../models');
const jwt = require('jsonwebtoken');

function signToken(user) {
  const payload = { id: user.id, role: user.role, fullName: user.fullName };
  return jwt.sign(payload, process.env.JWT_SECRET, { expiresIn: process.env.JWT_EXPIRES_IN || '1d' });
}

exports.register = async (req, res) => {
  try {
    const { fullName, email, password, role } = req.body;
    if (!fullName || !email || !password) return res.status(400).json({ message: 'Datos incompletos' });
    const exists = await User.findOne({ where: { email } });
    if (exists) return res.status(400).json({ message: 'Email ya registrado' });
    const user = await User.create({ fullName, email, password, role: role || 'Asesor' });
    const token = signToken(user);
    res.json({ token, user: { id: user.id, fullName: user.fullName, email: user.email, role: user.role } });
  } catch (err) {
    console.error(err);
    res.status(500).json({ message: 'Error interno' });
  }
};

exports.login = async (req, res) => {
  try {
    const { email, password } = req.body;
    const user = await User.findOne({ where: { email } });
    if (!user) return res.status(401).json({ message: 'Credenciales inválidas' });
    const ok = await user.comparePassword(password);
    if (!ok) return res.status(401).json({ message: 'Credenciales inválidas' });
    const token = signToken(user);
    res.json({ token, user: { id: user.id, fullName: user.fullName, email: user.email, role: user.role } });
  } catch (err) {
    console.error(err);
    res.status(500).json({ message: 'Error interno' });
  }
};

exports.me = async (req, res) => {
  const u = await User.findByPk(req.user.id, { attributes: ['id', 'fullName', 'email', 'role', 'avatar'] });
  res.json({ user: u });
};
EOF

cat > backend/src/middleware/auth.js <<'EOF'
const jwt = require('jsonwebtoken');
const { User } = require('../models');

exports.authenticate = async (req, res, next) => {
  const auth = req.headers.authorization;
  if (!auth) return res.status(401).json({ message: 'No token' });
  const token = auth.split(' ')[1];
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET);
    req.user = payload;
    req.fullUser = await User.findByPk(payload.id, { attributes: ['id','fullName','email','role'] });
    next();
  } catch (err) {
    return res.status(401).json({ message: 'Token inválido' });
  }
};

exports.authorize = (roles = []) => (req, res, next) => {
  if (!Array.isArray(roles)) roles = [roles];
  if (roles.length && !roles.includes(req.user.role)) {
    return res.status(403).json({ message: 'Acceso denegado' });
  }
  next();
};
EOF

cat > backend/src/routes/sales.js <<'EOF'
const express = require('express');
const router = express.Router();
const { authenticate, authorize } = require('../middleware/auth');
const salesController = require('../controllers/salesController');

router.use(authenticate);

// Asesor crea su venta
router.post('/', salesController.createSale);

// Get ventas propias (Asesor) o todas (Admin)
router.get('/', salesController.listSales);

// Obtener indicadores y reportes
router.get('/report/summary', salesController.reportSummary);

// Obtener una venta
router.get('/:id', salesController.getSale);

// Actualizar (solo Admin puede editar cualquier, asesor solo su propia venta)
router.put('/:id', salesController.updateSale);

// Eliminar (solo Admin)
router.delete('/:id', authorize('Administrador'), salesController.deleteSale);

module.exports = router;
EOF

cat > backend/src/controllers/salesController.js <<'EOF'
const { Sale, User, sequelize } = require('../models');
const { Op } = require('sequelize');

exports.createSale = async (req, res) => {
  try {
    const { title, description, amount, date, type } = req.body;
    const userId = req.user.id;
    if (!title || !amount) return res.status(400).json({ message: 'Datos incompletos' });
    const sale = await Sale.create({ title, description, amount, date: date || new Date(), type, userId });
    res.json({ sale, commission: (parseFloat(sale.amount) * 0.3).toFixed(2) });
  } catch (err) {
    console.error(err);
    res.status(500).json({ message: 'Error interno' });
  }
};

exports.listSales = async (req, res) => {
  try {
    const { from, to, userId, type } = req.query;
    const where = {};
    if (req.user.role === 'Asesor') where.userId = req.user.id;
    else if (userId) where.userId = userId;

    if (from || to) where.date = {};
    if (from) where.date[Op.gte] = new Date(from);
    if (to) where.date[Op.lte] = new Date(to);

    if (type) where.type = type;

    const sales = await Sale.findAll({ where, include: [{ model: User, attributes: ['id','fullName','email','role'] }], order: [['date','DESC']] });
    // attach commission
    const result = sales.map(s => ({
      id: s.id,
      title: s.title,
      amount: s.amount,
      date: s.date,
      type: s.type,
      user: s.User,
      commission: (parseFloat(s.amount) * 0.3).toFixed(2)
    }));
    res.json({ sales: result });
  } catch (err) {
    console.error(err);
    res.status(500).json({ message: 'Error interno' });
  }
};

exports.getSale = async (req, res) => {
  const sale = await Sale.findByPk(req.params.id, { include: [{ model: User, attributes: ['id','fullName','email','role'] }] });
  if (!sale) return res.status(404).json({ message: 'No existe' });
  if (req.user.role === 'Asesor' && sale.userId !== req.user.id) return res.status(403).json({ message: 'Acceso denegado' });
  res.json({ sale, commission: (parseFloat(sale.amount) * 0.3).toFixed(2) });
};

exports.updateSale = async (req, res) => {
  try {
    const sale = await Sale.findByPk(req.params.id);
    if (!sale) return res.status(404).json({ message: 'No existe' });
    if (req.user.role === 'Asesor' && sale.userId !== req.user.id) return res.status(403).json({ message: 'Acceso denegado' });
    await sale.update(req.body);
    res.json({ sale, commission: (parseFloat(sale.amount) * 0.3).toFixed(2) });
  } catch (err) {
    console.error(err);
    res.status(500).json({ message: 'Error interno' });
  }
};

exports.deleteSale = async (req, res) => {
  try {
    const sale = await Sale.findByPk(req.params.id);
    if (!sale) return res.status(404).json({ message: 'No existe' });
    await sale.destroy();
    res.json({ message: 'Eliminada' });
  } catch (err) {
    console.error(err);
    res.status(500).json({ message: 'Error interno' });
  }
};

exports.reportSummary = async (req, res) => {
  try {
    // filtros: from, to, groupBy (day/month/year)
    const { from, to, groupBy } = req.query;
    const replacements = {};
    let dateFilter = '';
    if (from) { dateFilter += " AND s.date >= :from"; replacements.from = from; }
    if (to) { dateFilter += " AND s.date <= :to"; replacements.to = to; }

    // groupBy -> day/month/year
    let groupExpr = "TO_CHAR(s.date, 'YYYY-MM')";
    if (groupBy === 'day') groupExpr = "TO_CHAR(s.date, 'YYYY-MM-DD')";
    else if (groupBy === 'year') groupExpr = "TO_CHAR(s.date, 'YYYY')";

    const sql = `
      SELECT u.id as userId, u."fullName" as userName,
             ${groupExpr} as period,
             SUM(s.amount)::numeric(12,2) as total_sales,
             SUM(s.amount)*0.3::numeric(12,2) as total_commission,
             COUNT(*) as sales_count
      FROM "Sales" s
      JOIN "Users" u ON u.id = s."userId"
      WHERE 1=1 ${dateFilter}
      GROUP BY u.id, u."fullName", period
      ORDER BY period DESC;
    `;

    const [results] = await sequelize.query(sql, { replacements });
    res.json({ data: results });
  } catch (err) {
    console.error(err);
    res.status(500).json({ message: 'Error interno' });
  }
};
EOF

cat > backend/.gitignore <<'EOF'
node_modules
.env
EOF

# ---------- Frontend ----------
mkdir -p frontend/src/app/components
mkdir -p frontend/src/app/services
mkdir -p frontend/src/styles

cat > frontend/package.json <<'EOF'
{
  "name": "agencia-frontend",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "ng serve --open",
    "build": "ng build"
  },
  "dependencies": {
    "@angular/animations": "^15.2.0",
    "@angular/common": "^15.2.0",
    "@angular/compiler": "^15.2.0",
    "@angular/core": "^15.2.0",
    "@angular/forms": "^15.2.0",
    "@angular/platform-browser": "^15.2.0",
    "@angular/platform-browser-dynamic": "^15.2.0",
    "@angular/router": "^15.2.0",
    "chart.js": "^4.4.0",
    "hammerjs": "^2.0.8"
  },
  "devDependencies": {
    "tailwindcss": "^3.5.0",
    "@angular/cli": "^15.2.0",
    "typescript": "~4.9.5"
  }
}
EOF

cat > frontend/tailwind.config.cjs <<'EOF'
module.exports = {
  content: ['./src/**/*.{html,ts}'],
  theme: {
    extend: {
      colors: {
        primary: '#1E3A8A',
        accent: '#0EA5E9',
        neutral: '#F3F4F6'
      }
    }
  },
  plugins: []
};
EOF

cat > frontend/src/styles.css <<'EOF'
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Paleta moderna: azul, blanco, grises */
body {
  @apply bg-neutral text-gray-800;
}
EOF

cat > frontend/src/main.ts <<'EOF'
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';

platformBrowserDynamic().bootstrapModule(AppModule)
  .catch(err => console.error(err));
EOF

cat > frontend/src/app/app.module.ts <<'EOF'
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpClientModule, HTTP_INTERCEPTORS } from '@angular/common/http';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';

import { AppComponent } from './app.component';
import { LoginComponent } from './components/login.component';
import { RegisterComponent } from './components/register.component';
import { DashboardComponent } from './components/dashboard.component';
import { SaleFormComponent } from './components/sale-form.component';
import { SalesListComponent } from './components/sales-list.component';

import { AuthService } from './services/auth.service';
import { SalesService } from './services/sales.service';
import { AuthInterceptor } from './services/auth.interceptor';

@NgModule({
  declarations: [
    AppComponent,
    LoginComponent,
    RegisterComponent,
    DashboardComponent,
    SaleFormComponent,
    SalesListComponent
  ],
  imports: [ BrowserModule, HttpClientModule, FormsModule, ReactiveFormsModule ],
  providers: [
    AuthService,
    SalesService,
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true }
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}
EOF

cat > frontend/src/app/services/auth.service.ts <<'EOF'
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

const API = 'http://localhost:4000/api';

@Injectable()
export class AuthService {
  tokenKey = 'agencia_token';
  userKey = 'agencia_user';
  constructor(private http: HttpClient) {}

  register(payload: any) { return this.http.post(`${API}/auth/register`, payload); }
  login(payload: any) { return this.http.post(`${API}/auth/login`, payload); }
  me() { return this.http.get(`${API}/auth/me`); }

  saveSession(token: string, user: any) {
    localStorage.setItem(this.tokenKey, token);
    localStorage.setItem(this.userKey, JSON.stringify(user));
  }
  getToken() { return localStorage.getItem(this.tokenKey); }
  getUser() { const u = localStorage.getItem(this.userKey); return u ? JSON.parse(u) : null; }
  logout() { localStorage.removeItem(this.tokenKey); localStorage.removeItem(this.userKey); }
  isLogged() { return !!this.getToken(); }
}
EOF

cat > frontend/src/app/services/auth.interceptor.ts <<'EOF'
import { Injectable } from '@angular/core';
import { HttpInterceptor, HttpRequest, HttpHandler } from '@angular/common/http';
import { AuthService } from './auth.service';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private auth: AuthService) {}
  intercept(req: HttpRequest<any>, next: HttpHandler) {
    const token = this.auth.getToken();
    if (token) {
      const cloned = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
      return next.handle(cloned);
    }
    return next.handle(req);
  }
}
EOF

cat > frontend/src/app/services/sales.service.ts <<'EOF'
import { Injectable } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';
const API = 'http://localhost:4000/api';

@Injectable()
export class SalesService {
  constructor(private http: HttpClient) {}
  create(payload: any) { return this.http.post(`${API}/sales`, payload); }
  list(filters?: any) {
    let params = new HttpParams();
    if (filters) Object.keys(filters).forEach(k => { if (filters[k]) params = params.set(k, filters[k]); });
    return this.http.get(`${API}/sales`, { params });
  }
  reportSummary(params?: any) {
    let p = new HttpParams();
    if (params) Object.keys(params).forEach(k => { if (params[k]) p = p.set(k, params[k]); });
    return this.http.get(`${API}/sales/report/summary`, { params: p });
  }
}
EOF

cat > frontend/src/app/components/login.component.ts <<'EOF'
import { Component } from '@angular/core';
import { AuthService } from '../services/auth.service';
@Component({
  selector: 'app-login',
  template: `
  <div class="min-h-screen flex items-center justify-center">
    <div class="w-full max-w-md bg-white p-6 rounded-lg shadow">
      <h2 class="text-2xl font-semibold text-primary mb-4">Iniciar sesión</h2>
      <form (ngSubmit)="onSubmit()">
        <input [(ngModel)]="email" name="email" placeholder="Correo" class="w-full mb-2 p-2 border rounded" required>
        <input [(ngModel)]="password" name="password" placeholder="Contraseña" type="password" class="w-full mb-4 p-2 border rounded" required>
        <button class="w-full bg-primary text-white py-2 rounded">Entrar</button>
      </form>
      <p class="mt-4 text-sm text-gray-500">¿No tienes cuenta? <a class="text-accent" href="">Regístrate</a></p>
    </div>
  </div>`
})
export class LoginComponent {
  email = ''; password = '';
  constructor(private auth: AuthService) {}
  onSubmit() {
    this.auth.login({ email: this.email, password: this.password }).subscribe({
      next: (res: any) => { this.auth.saveSession(res.token, res.user); window.location.href = '/'; },
      error: (err) => alert(err.error?.message || 'Error')
    });
  }
}
EOF

cat > frontend/src/app/components/register.component.ts <<'EOF'
import { Component } from '@angular/core';
import { AuthService } from '../services/auth.service';
@Component({
  selector: 'app-register',
  template: `
  <div class="min-h-screen flex items-center justify-center">
    <div class="w-full max-w-md bg-white p-6 rounded-lg shadow">
      <h2 class="text-2xl font-semibold text-primary mb-4">Registrarse</h2>
      <form (ngSubmit)="onSubmit()">
        <input [(ngModel)]="fullName" name="fullName" placeholder="Nombre completo" class="w-full mb-2 p-2 border rounded" required>
        <input [(ngModel)]="email" name="email" placeholder="Correo" class="w-full mb-2 p-2 border rounded" required>
        <input [(ngModel)]="password" name="password" placeholder="Contraseña" type="password" class="w-full mb-4 p-2 border rounded" required>
        <select [(ngModel)]="role" name="role" class="w-full mb-4 p-2 border rounded">
          <option value="Asesor">Asesor</option>
          <option value="Administrador">Administrador</option>
        </select>
        <button class="w-full bg-primary text-white py-2 rounded">Crear cuenta</button>
      </form>
    </div>
  </div>`
})
export class RegisterComponent {
  fullName = ''; email = ''; password = ''; role = 'Asesor';
  constructor(private auth: AuthService) {}
  onSubmit() {
    this.auth.register({ fullName: this.fullName, email: this.email, password: this.password, role: this.role })
    .subscribe({ next: (res: any) => { this.auth.saveSession(res.token, res.user); window.location.href = '/'; },
      error: err => alert(err.error?.message || 'Error') });
  }
}
EOF

cat > frontend/src/app/components/sale-form.component.ts <<'EOF'
import { Component, Output, EventEmitter } from '@angular/core';
import { SalesService } from '../services/sales.service';
@Component({
  selector: 'app-sale-form',
  template: `
  <div class="bg-white p-4 rounded shadow">
    <h3 class="font-semibold mb-2">Registrar venta</h3>
    <form (ngSubmit)="onSubmit()">
      <input [(ngModel)]="title" name="title" placeholder="Título" class="w-full mb-2 p-2 border rounded" required>
      <input [(ngModel)]="amount" name="amount" type="number" placeholder="Monto" class="w-full mb-2 p-2 border rounded" required>
      <textarea [(ngModel)]="description" name="description" placeholder="Descripción" class="w-full mb-2 p-2 border rounded"></textarea>
      <button class="bg-accent text-white px-4 py-2 rounded">Guardar</button>
    </form>
  </div>`
})
export class SaleFormComponent {
  title=''; amount=0; description='';
  @Output() saved = new EventEmitter();
  constructor(private sales: SalesService) {}
  onSubmit() {
    this.sales.create({ title: this.title, amount: this.amount, description: this.description }).subscribe({
      next: (res:any) => { alert('Venta registrada. Comisión: ' + res.commission); this.saved.emit(); this.title=''; this.amount=0; this.description=''; },
      error: (err) => alert(err.error?.message || 'Error')
    });
  }
}
EOF

cat > frontend/src/app/components/sales-list.component.ts <<'EOF'
import { Component, Input, OnInit } from '@angular/core';
import { SalesService } from '../services/sales.service';
@Component({
  selector: 'app-sales-list',
  template: `
  <div class="bg-white p-4 rounded shadow mt-4">
    <h3 class="font-semibold mb-2">Ventas</h3>
    <div *ngIf="sales?.length === 0">Sin ventas</div>
    <table *ngIf="sales?.length" class="w-full table-auto">
      <thead><tr><th>Fecha</th><th>Título</th><th>Monto</th><th>Comisión</th><th>Asesor</th></tr></thead>
      <tbody>
        <tr *ngFor="let s of sales">
          <td>{{s.date | date:'short'}}</td>
          <td>{{s.title}}</td>
          <td>{{s.amount}}</td>
          <td>{{s.commission}}</td>
          <td>{{s.user?.fullName}}</td>
        </tr>
      </tbody>
    </table>
  </div>`
})
export class SalesListComponent implements OnInit {
  @Input() filters: any;
  sales: any[] = [];
  constructor(private salesService: SalesService) {}
  ngOnInit() { this.load(); }
  load() {
    this.salesService.list(this.filters).subscribe((res:any) => this.sales = res.sales);
  }
}
EOF

cat > frontend/src/app/components/dashboard.component.ts <<'EOF'
import { Component, OnInit } from '@angular/core';
import { SalesService } from '../services/sales.service';
import Chart from 'chart.js/auto';
@Component({
  selector: 'app-dashboard',
  template: `
  <div class="p-4">
    <div class="flex gap-4">
      <div class="flex-1 bg-white p-4 rounded shadow">
        <h4 class="font-semibold">KPIs</h4>
        <div class="grid grid-cols-3 gap-2 mt-3">
          <div class="p-3 bg-gray-50 rounded">
            <div class="text-sm text-gray-500">Ventas totales</div>
            <div class="text-2xl font-bold">{{totalSales || 0}}</div>
          </div>
          <div class="p-3 bg-gray-50 rounded">
            <div class="text-sm text-gray-500">Comisiones</div>
            <div class="text-2xl font-bold">{{totalCommission || 0}}</div>
          </div>
          <div class="p-3 bg-gray-50 rounded">
            <div class="text-sm text-gray-500">Asesores</div>
            <div class="text-2xl font-bold">{{uniqueAdvisors || 0}}</div>
          </div>
        </div>
      </div>
      <div class="w-1/3 bg-white p-4 rounded shadow">
        <h4 class="font-semibold">Resumen</h4>
        <canvas id="pieChart"></canvas>
      </div>
    </div>
    <div class="mt-4 bg-white p-4 rounded shadow">
      <h4 class="font-semibold">Tendencia</h4>
      <canvas id="lineChart"></canvas>
    </div>
  </div>`
})
export class DashboardComponent implements OnInit {
  totalSales: any = 0; totalCommission: any = 0; uniqueAdvisors = 0;
  constructor(private salesService: SalesService) {}
  ngOnInit() {
    this.salesService.reportSummary({ groupBy: 'month' }).subscribe((res:any) => {
      const data = res.data || [];
      // compute KPIs
      this.totalSales = data.reduce((s:any, r:any) => s + parseFloat(r.total_sales), 0).toFixed(2);
      this.totalCommission = data.reduce((s:any, r:any) => s + parseFloat(r.total_commission), 0).toFixed(2);
      this.uniqueAdvisors = new Set(data.map((d:any)=>d.userId)).size;
      // Pie chart by advisor (top 5)
      const byAdvisor: any = {};
      data.forEach((r:any)=> { byAdvisor[r.userName] = (byAdvisor[r.userName]||0) + parseFloat(r.total_sales); });
      const labels = Object.keys(byAdvisor);
      const values = Object.values(byAdvisor);
      new Chart((document.getElementById('pieChart') as any), { type: 'pie', data: { labels, datasets: [{ data: values, backgroundColor: ['#1E3A8A','#0EA5E9','#60A5FA','#93C5FD','#DBEAFE'] }] } });
      // Line chart (sales per period)
      const periods = [...new Set(data.map((d:any)=>d.period))].reverse();
      const totals = periods.map(p => data.filter((x:any)=>x.period===p).reduce((s:any,r:any)=>s+parseFloat(r.total_sales),0));
      new Chart((document.getElementById('lineChart') as any), { type: 'line', data: { labels: periods, datasets: [{ label: 'Ventas', data: totals, borderColor: '#1E3A8A', tension: 0.3 }] } });
    });
  }
}
EOF

cat > frontend/.gitignore <<'EOF'
node_modules
dist
EOF

# ---------- Initialize git and create repo ----------
echo ">> Inicializando git..."
git init -q
git add -A
git commit -m "Initial commit — Agencia Viajes app (backend + frontend)" -q

# Try to create the GitHub repo with gh (recommended)
if command -v gh >/dev/null 2>&1; then
  echo ">> Creando repositorio en GitHub via gh: $OWNER/$REPO"
  # If repo exists, gh will error; try to create, otherwise skip
  if gh repo view "$OWNER/$REPO" >/dev/null 2>&1; then
    echo "-> El repositorio ya existe en GitHub: ${OWNER}/${REPO}. Se usará como remote."
    git remote add origin "https://github.com/${OWNER}/${REPO}.git" || true
  else
    gh repo create "${OWNER}/${REPO}" --${PUBLIC} --description "${DESCRIPTION}" --confirm --source=. --remote=origin
  fi

  echo ">> Push al repo remoto..."
  git branch -M main
  git push -u origin main -q
  echo ">> Hecho: el repositorio público https://github.com/${OWNER}/${REPO} fue creado y el código subido."

else
  # Fallback: instruct user how to create repo manually and push
  echo ">> gh (GitHub CLI) no está instalado. No puedo crear el repo automáticamente."
  echo "Sigue estos pasos para crear el repo y empujar el código:"
  echo "  1) Ve a https://github.com/new y crea un nuevo repositorio público llamado ${REPO} bajo la cuenta ${OWNER}."
  echo "  2) En tu terminal, agrega el remoto y empuja:"
  echo "       git remote add origin https://github.com/${OWNER}/${REPO}.git"
  echo "       git branch -M main"
  echo "       git push -u origin main"
fi

echo
echo ">> Siguientes pasos recomendados:"
echo "  - Entra a backend/, copia .env.example a .env y configura DATABASE_URL y JWT_SECRET."
echo "  - Crea la base de datos PostgreSQL y ejecuta backend/db/init.sql para crear tablas/seed."
echo "  - Instala dependencias:"
echo "       cd backend && npm install"
echo "       cd ../frontend && npm install"
echo "  - Levanta backend: npm run dev (en backend)"
echo "  - Levanta frontend: npm start (en frontend)"
echo
echo "Script finalizado."
