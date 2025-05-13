<html>
<body>
<hr>
<h2>📘 Hotel Reservation Management System – Project Wiki</h2>
<h3>📝 Introduction</h3>
<p>For our Database Systems II final project, we developed a <strong>Hotel Reservation Management System</strong> using <strong>PostgreSQL</strong> and a <strong>Flask REST API</strong>. This system supports user registration, hotel room management, reservation creation, payment processing, and secure role-based access control.</p>
<p>We focused on building a secure, scalable, and maintainable backend, integrating SQL logic through <strong>PL/pgSQL procedures, triggers, cursors, and views</strong>, ensuring that business logic runs inside the database.</p>
<hr>
<h3>🎯 What We Did</h3>
<p>We built a backend system that allows:</p>
<ul>
<li>
<p>Clients to register, log in, view room availability, make and cancel reservations, and process payments.</p>
</li>
<li>
<p>Receptionists to manage reservations and access client data.</p>
</li>
<li>
<p>Admins to manage all system data including users, rooms, and payments.</p>
</li>
</ul>
<p>We used <strong>PostgreSQL for the database</strong>, hosted on <code inline="">aid.estgoh.ipc.pt</code>, and <strong>deployed the API with Flask on Vercel</strong>. All API endpoints exchange data using JSON over HTTP and were tested using <strong>POSTMAN</strong>.</p>
<hr>
<h3>🧱 Tech Stack</h3>
<ul>
<li>
<p><strong>Backend</strong>: Flask (Python)</p>
</li>
<li>
<p><strong>Database</strong>: PostgreSQL + PL/pgSQL</p>
</li>
<li>
<p><strong>Auth</strong>: JWT (token-based) + bcrypt (secure password hashing)</p>
</li>
<li>
<p><strong>Image Handling</strong>: Stored as <code inline="">BYTEA</code> in PostgreSQL</p>
</li>
<li>
<p><strong>Deployment</strong>: Vercel (API), aid.estgoh.ipc.pt (DB)</p>
</li>
<li>
<p><strong>Testing</strong>: POSTMAN</p>
</li>
</ul>
<hr>
<h3>🔐 Security &amp; Roles</h3>
<p>We implemented a secure authentication and authorization system:</p>
<ul>
<li>
<p>Passwords are hashed using <strong>bcrypt</strong></p>
</li>
<li>
<p>Authentication via <strong>JWT</strong></p>
</li>
<li>
<p>PostgreSQL <strong>roles and privileges</strong>:</p>
<ul>
<li>
<p><code inline="">admin_role</code>: Full access</p>
</li>
<li>
<p><code inline="">rececionista_role</code>: Reservation/payment management</p>
</li>
<li>
<p><code inline="">cliente_role</code>: Personal reservations only</p>
</li>
</ul>
</li>
<li>
<p><strong>Views</strong> restrict clients to only their own data</p>
</li>
<li>
<p>All protected routes require a valid <strong>JWT token</strong></p>
</li>
</ul>
<hr>
<h3>📡 API Endpoints</h3>
<p>Below is a complete list of all the endpoints we implemented:</p>

Endpoint | Method | Description
-- | -- | --
/auth/register | POST | Register a new client user with encrypted password.
/auth/login | POST | Authenticate user with email/password. Returns JWT.
/registarEmpregado | POST | Register a new admin or receptionist with proper role assignment.
/inserir_quarto | POST | Add a new room to the system.
/quartos_disponiveis | GET | Retrieve available rooms for a given date range.
/upload-imagem | POST | Upload a room image to the database as BYTEA.
/request-imagem | POST | Retrieve a room image in base64 format.
/mudar_tipo_quarto | POST | Update the room type (admin only).
/mudar_preco_quarto | POST | Update the room price (admin only).
/inserir_reserva | POST | Create a new reservation using a PL/pgSQL procedure.
/pagar_reserva | POST | Process a reservation payment and update its status.
/cancelar_reserva | POST | Cancel an existing reservation, applying penalty rules if needed.
/ver_reservas_cliente | POST | View all active and past reservations for the authenticated client.
/ver_todas_reservas_admin | POST | View all reservations in the system (admin only).
/ver_todos_os_pagamentos | POST | View all payments in the system (admin only).
/ver_pagamentos_cliente | POST | View payment history of the logged-in client.
/quarto_individual_livre | GET | Check if there is at least one individual room available.


<p><strong>Note:</strong> All endpoints except registration and login require <strong>JWT Authorization</strong> in the header.</p>
<hr>
<h3>⚙️ Backend Features</h3>
<ul>
<li>
<p><strong>Secure login</strong> with <code inline="">bcrypt</code> + JWT</p>
</li>
<li>
<p><strong>User role management</strong> with PostgreSQL roles and <code inline="">GRANT</code></p>
</li>
<li>
<p><strong>Room image upload</strong> and retrieval using <code inline="">BYTEA</code></p>
</li>
<li>
<p><strong>Partitioning</strong> of reservations by year for performance</p>
</li>
<li>
<p><strong>Audit logging</strong> using triggers and audit tables</p>
</li>
<li>
<p><strong>Indexing</strong> on key columns (email, reservation date, status)</p>
</li>
<li>
<p><strong>Cursor logic</strong> to dynamically adjust prices</p>
</li>
</ul>
<hr>
<h3>🧪 SQL Logic &amp; Optimization</h3>
<ul>
<li>
<p><strong>Triggers</strong> to track reservation updates and cancellations</p>
</li>
<li>
<p><strong>Stored procedures</strong> for reservation creation</p>
</li>
<li>
<p><strong>Secure views</strong> to isolate client data</p>
</li>
<li>
<p><strong>Cursors</strong> to increment prices dynamically</p>
</li>
<li>
<p><strong>Partitioned tables</strong> to enhance query performance</p>
</li>
<li>
<p><strong>Explain Plans (EXPLAIN)</strong> used to show optimization</p>
</li>
</ul>
<hr>
<h3>📥 Deliverables</h3>
<ul>
<li>
<p>SQL Scripts: Tables, functions, triggers, views, procedures</p>
</li>
<li>
<p>API source code (Flask)</p>
</li>
<li>
<p>Database ER Diagram and relational model</p>
</li>
<li>
<p>Backup file of the PostgreSQL DB</p>
</li>
<li>
<p>API and user documentation</p>
</li>
<li>
<p>Installation and usage manuals</p>
</li>
</ul>
<hr>
<h3>🚀 How to Run</h3>
<p><strong>Database:</strong></p>
<ol>
<li>
<p>Install PostgreSQL</p>
</li>
<li>
<p>Run provided SQL scripts to create schema and load functions</p>
</li>
<li>
<p>Create roles and users with <code inline="">GRANT</code>s</p>
</li>
<li>
<p>Restore backup (optional)</p>
</li>
</ol>
<p><strong>API:</strong></p>
<ol>
<li>
<p>Clone repo</p>
</li>
<li>
<p>Add <code inline="">.env</code> with DB credentials and JWT secret</p>
</li>
<li>
<p>Install dependencies: <code inline="">pip install -r requirements.txt</code></p>
</li>
<li>
<p>Run locally with <code inline="">flask run</code> or deploy to Vercel</p>
</li>
</ol>
<hr>
<h3>👥 Team &amp; Work Division</h3>
<p>This project was developed by a team of two students. All 21 official tasks were distributed equally and tracked in the report. Work included design, implementation, testing, and documentation. The final evaluation was done individually via oral defense.</p>
<hr>
<p>Would you like this saved as <code inline="">.md</code> files for a GitHub Wiki or converted into a single <code inline="">README.md</code> for your repo root?</p></body></html><!--EndFragment-->
</body>
</html>