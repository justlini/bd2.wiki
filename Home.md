<html>
<body>
<hr>
<h2>📘 Hotel Reservation Management System – Project Wiki</h2>
<h3>📝 Introduction</h3>
<p>For our Database Systems II practical assignment, we developed a <strong>Hotel Reservation Management System</strong> using <strong>PostgreSQL</strong> and a <strong>REST API built with Flask</strong>. This project was designed to simulate a real-world software development scenario where we had to implement, test, and deploy a fully functional backend system for managing hotel reservations. We focused on both the technical aspects (like database logic and API design) and practical concerns (such as security, backups, and user permissions).</p>
<hr>
<h3>🎯 What We Built</h3>
<p>We designed and implemented a system that allows clients to <strong>register, log in, browse available rooms, make and cancel reservations, and process payments</strong>. Different user roles were implemented (Admin, Receptionist, Client), each with specific permissions. The API was developed in Flask and hosted on <strong>Vercel</strong>, while the PostgreSQL database was deployed on the <strong>aid.estgoh.ipc.pt</strong> server.</p>
<p>Key aspects of our system:</p>
<ul>
<li>
<p><strong>Secure authentication</strong> using JWT and bcrypt</p>
</li>
<li>
<p><strong>Role-based permissions</strong> in PostgreSQL</p>
</li>
<li>
<p><strong>Advanced database features</strong> like triggers, partitions, cursors, and stored procedures</p>
</li>
<li>
<p><strong>Audit logging</strong> for key operations</p>
</li>
<li>
<p><strong>Backup and recovery mechanisms</strong></p>
</li>
<li>
<p><strong>Image upload</strong> support using BYTEA</p>
</li>
</ul>
<hr>
<h3>🧱 System Architecture</h3>
<ul>
<li>
<p><strong>Backend</strong>: Python + Flask REST API</p>
</li>
<li>
<p><strong>Database</strong>: PostgreSQL (PL/pgSQL)</p>
</li>
<li>
<p><strong>Hosting</strong>: Vercel (API), aid.estgoh.ipc.pt (Database)</p>
</li>
<li>
<p><strong>Data format</strong>: JSON over HTTP</p>
</li>
<li>
<p><strong>Testing</strong>: POSTMAN</p>
</li>
</ul>
<p>We ensured that <strong>all logic</strong> related to reservations, pricing, and cancellations was implemented directly in <strong>SQL/PLpgSQL</strong> inside the database—not in the Flask backend, as required.</p>
<hr>
<h3>🔐 Security &amp; Authentication</h3>
<p>We implemented secure login with hashed passwords (using <code inline="">bcrypt</code>) and token-based authentication (<code inline="">JWT</code>). Every protected API endpoint checks the JWT to validate user identity and roles. We also created <strong>PostgreSQL roles and GRANTs</strong> for:</p>
<ul>
<li>
<p><code inline="">admin_role</code>: Full access to the database</p>
</li>
<li>
<p><code inline="">rececionista_role</code>: Limited to managing reservations and payments</p>
</li>
<li>
<p><code inline="">cliente_role</code>: Only allowed to view and cancel their own reservations</p>
</li>
</ul>
<p>We used <strong>views</strong> to enforce access control for clients and prevent data leakage.</p>
<hr>
<h3>📦 Key Features We Implemented</h3>
<h4>🔐 User Management</h4>
<ul>
<li>
<p>Registration and login with encrypted passwords</p>
</li>
<li>
<p>JWT-based authentication</p>
</li>
<li>
<p>Role and permission management with PostgreSQL GRANTs</p>
</li>
</ul>
<h4>🏨 Room Management</h4>
<ul>
<li>
<p>Create, update, and delete rooms</p>
</li>
<li>
<p>Upload and store room images in PostgreSQL using <code inline="">BYTEA</code></p>
</li>
<li>
<p>Retrieve images via API</p>
</li>
</ul>
<h4>📅 Reservations</h4>
<ul>
<li>
<p>Create reservations using PL/pgSQL procedures that check availability</p>
</li>
<li>
<p>Cancel reservations with penalty logic</p>
</li>
<li>
<p>View client-specific reservations (active &amp; historical)</p>
</li>
<li>
<p>Partitioning the <code inline="">reservas</code> table by year to optimize performance</p>
</li>
</ul>
<h4>💳 Payments</h4>
<ul>
<li>
<p>Register and process payments</p>
</li>
<li>
<p>Automatically update reservation status</p>
</li>
<li>
<p>View payment history</p>
</li>
</ul>
<h4>📈 Optimization</h4>
<ul>
<li>
<p>Added indexes to speed up login (email), availability queries (dates), and status filters</p>
</li>
<li>
<p>Used cursors to increase reservation prices based on dynamic conditions</p>
</li>
<li>
<p>Used <code inline="">EXPLAIN</code> to demonstrate performance gains</p>
</li>
</ul>
<h4>📜 Audit &amp; Backup</h4>
<ul>
<li>
<p>Audit table to log critical actions (who, when, what)</p>
</li>
<li>
<p>Triggers for create/update/delete events on reservations</p>
</li>
<li>
<p>Full backup script for database restoration</p>
</li>
</ul>
<hr>
<html>
<body>
<!--StartFragment--><html><head></head><body>
Endpoint | Method | Descrição
-- | -- | --
/auth/register | POST | Regista um novo cliente no sistema com encriptação de senha (bcrypt).
/auth/login | POST | Autentica um utilizador com email e senha. Retorna um token JWT.
/registarEmpregado | POST | Regista um novo funcionário (admin ou rececionista), com atribuição de role.
/inserir_quarto | POST | Adiciona um novo quarto ao sistema, com tipo e preço definidos.
/quartos_disponiveis | GET | Retorna a lista de quartos disponíveis com base nas datas fornecidas.
/upload-imagem | POST | Faz upload da imagem de um quarto, armazenando-a como BYTEA no PostgreSQL.
/request-imagem | POST | Retorna a imagem de um quarto específico, em base64.
/mudar_tipo_quarto | POST | Permite a um admin alterar o tipo de um quarto.
/mudar_preco_quarto | POST | Permite a um admin alterar o preço de um quarto.
/inserir_reserva | POST | Cria uma nova reserva verificando a disponibilidade. Usa procedure PL/pgSQL.
/cancelar_reserva | POST | Cancela uma reserva ativa com aplicação de regras de penalização.
/pagar_reserva | POST | Processa o pagamento de uma reserva, atualizando o estado.
/ver_reservas_cliente | POST | Mostra todas as reservas do cliente autenticado.
/ver_todas_reservas_admin | POST | Mostra todas as reservas do sistema (admin only).
/ver_todos_os_pagamentos | POST | Mostra todos os pagamentos processados no sistema (admin only).
/ver_pagamentos_cliente | POST | Mostra o histórico de pagamentos do cliente autenticado.
/quarto_individual_livre | GET | Verifica se existe pelo menos um quarto individual livre para uma data.

</body></html><!--EndFragment-->
</body>
</html>

<p>All endpoints (except login/register) are protected by JWT.</p>
<hr>
<h3>🧪 What We Delivered</h3>
<ul>
<li>
<p>Entity-Relationship (ER) Diagram</p>
</li>
<li>
<p>Relational Model and Table Scripts</p>
</li>
<li>
<p>PL/pgSQL procedures, triggers, cursors, and views</p>
</li>
<li>
<p>Indexes and partitioning strategies</p>
</li>
<li>
<p>Full API with documentation</p>
</li>
<li>
<p>Backup of the PostgreSQL database</p>
</li>
<li>
<p>Installation and user manuals</p>
</li>
</ul>
<hr>
<h3>⚙️ How to Run the Project</h3>
<h4>Database Setup</h4>
<ol>
<li>
<p>Install PostgreSQL</p>
</li>
<li>
<p>Run the provided SQL scripts to create tables, functions, and triggers</p>
</li>
<li>
<p>Load sample users and assign roles</p>
</li>
<li>
<p>Grant privileges using GRANT</p>
</li>
</ol>
<h4>API Setup</h4>
<ol>
<li>
<p>Clone this repo</p>
</li>
<li>
<p>Create a <code inline="">.env</code> file with DB credentials and JWT secret</p>
</li>
<li>
<p>Install dependencies:</p>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
</li>
<li>
<p>Run the app locally:</p>
<pre><code class="language-bash">flask run
</code></pre>
</li>
<li>
<p>Or deploy to <strong>Vercel</strong> for production</p>
</li>
</ol>
<hr>
<h3>👥 Team &amp; Contribution</h3>
<p>We worked in a team of two. The tasks listed in the project guidelines (1–21) were divided evenly and documented in the annex of the report. We collaborated closely throughout the project using GitHub for version control.</p>
<hr>
<p>Let me know if you'd like this split into <code inline="">.md</code> files for GitHub Wiki pages or converted into a <code inline="">README.md</code> for the main repository!</p></body></html><!--EndFragment-->
</body>
</html>
