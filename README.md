<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>ProcuraAi</title>

<style>
body{
margin:0;
font-family:Arial,sans-serif;
background:#0b1020;
color:white;
display:flex;
justify-content:center;
align-items:center;
height:100vh;
}

.container{
text-align:center;
width:90%;
max-width:700px;
}

h1{
font-size:48px;
margin-bottom:20px;
}

input{
width:100%;
padding:16px;
border:none;
border-radius:30px;
font-size:18px;
outline:none;
}

button{
margin-top:12px;
padding:12px 24px;
border:none;
border-radius:20px;
background:#2563eb;
color:white;
font-size:16px;
cursor:pointer;
}

#resposta{
margin-top:20px;
font-size:18px;
line-height:1.5;
}
</style>
</head>
<body>

<div class="container">
<h1>ProcuraAi</h1>

<input id="pergunta" placeholder="Pergunte qualquer coisa...">
<button onclick="responder()">Pesquisar</button>

<div id="resposta"></div>
</div>

<script>
function responder(){
const pergunta =
document.getElementById("pergunta").value.toLowerCase();

let resposta = "Ainda estou aprendendo isso 👀";

if(pergunta.includes("oi")){
resposta = "Oi 👋 Bem-vindo ao ProcuraAi!";
}
else if(pergunta.includes("quem
