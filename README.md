# Pet Management System

A aplicação web desenvolvida tem como propósito facilitar e modernizar o gerenciamento de clínicas veterinárias, oferecendo uma solução completa e intuitiva para o controle de informações essenciais do dia a dia. Entre suas principais funcionalidades, destacam-se o cadastro de PETs, o agendamento de consultas e o gerenciamento de usuários, garantindo maior eficiência e organização para a equipe da clínica.

## Tecnologias Utilizadas no Desenvolvimento da Aplicação
A aplicação web foi desenvolvida utilizando o Laravel, um dos frameworks PHP mais populares e robustos da atualidade. Para a autenticação, foi utilizado o Laravel Jetstream, um pacote oficial que oferece funcionalidades prontas. A aplicação está integrada a um banco de dados MySQL, responsável por armazenar de forma estruturada todas as informações da clínica, como dados dos PETs, agendamentos e usuários. O Laravel facilita essa integração através do Eloquent ORM, que permite uma interação eficiente e intuitiva com o banco de dados.

## Relatório de Vulnerabilidades
Na disciplina de Segurança da Informação, desenvolvemos um relatório expondo algumas vulnerabilidades que encontramos no nosso sistema:
[Relatório de Vulnerabilidades do Sistema](https://github.com/LeonardoSanga/PetManagementSystem/blob/master/PetManagementSystem/pentest_reports/vulnerability_report.pdf)

## Instruções para Rodar a Aplicação
### 1. Clonar o projeto
git clone https://github.com/LeonardoSanga/PetManagementSystem.git<br>
cd .\PetManagementSystem\PetManagementSystem\   
### 2. Instalar as dependências com o Composer
composer install
### 3. Criar o arquivo .env
cp .env.example .env
### 4. Gerar a chave da aplicação
php artisan key:generate
### 5. Configurar o banco de dados no .env
Edite o .env com suas credenciais de banco de dados (altere abaixo se necessário)<br><br>
DB_CONNECTION=mysql<br>
DB_HOST=127.0.0.1<br>
DB_PORT=3306<br>
DB_DATABASE=sancet<br>
DB_USERNAME=root<br>
DB_PASSWORD=
### 6. Criar o banco de dados
Crie o banco de dados (nome: sancet) no seu SGBD MySQL. Pode fazer isso via terminal phpMyAdmin.
### 7. Rodar as migrações
php artisan migrate
### 8. Rodar
npm install<br>
npm run dev
### 9. Rodar o servidor
php artisan serve


## Aplicação em funcionamento

### Tela Inicial
![image](https://github.com/user-attachments/assets/f1bb8ba4-ff75-425b-a719-b9540a7d3770)
![image](https://github.com/user-attachments/assets/9eb0e2db-4aa7-4e24-8312-69dab7fbe5d2)

### Tela de Listagem dos PETs
![image](https://github.com/user-attachments/assets/7d884e0c-e34f-4164-8060-ca8c4154b39c)

### Tela de Cadastro de PET
![image](https://github.com/user-attachments/assets/ee461212-e8b7-4384-98fe-6866b4837105)

### Tela de Edição do PET
![image](https://github.com/user-attachments/assets/55a742a3-8cad-4442-af35-f871b244c4c9)

### Tela de Listagem de Consultas
![image](https://github.com/user-attachments/assets/fb42d92f-7ded-45cd-a90c-25cf7d2631fa)

## Exclusivo de Usuário Administrador 

### Tela de Listagem dos Usuários
![image](https://github.com/user-attachments/assets/fe9a681f-be36-49f8-958f-c959aa63a969)

### Tela de Edição de Usuário
![image](https://github.com/user-attachments/assets/6a76e97a-559c-4a5a-94a0-330513f92a9f)

### Tela de Agendamento de Consultas
![image](https://github.com/user-attachments/assets/389c9c97-38d9-4854-acfb-fabae7c23d03)
![image](https://github.com/user-attachments/assets/12f94672-a516-48e5-9000-ad60f8ce1141)

### Acesso a todos os PETs
![image](https://github.com/user-attachments/assets/1f3b366a-51d1-4c42-bb7a-36a25dfc0f46)

### Acesso a todas as consultas
![image](https://github.com/user-attachments/assets/0f99fa84-8763-4031-ac53-6b7e976fc51f)


