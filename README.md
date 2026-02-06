// server.js
const express = require('express');
const http = require('http');
const socketIo = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = socketIo(server);

io.on('connection', (socket) => {
    console.log('Клиент подключился');
    socket.on('call', (data) => {
        socket.broadcast.emit('call', data);
    });
});

server.listen(3000, () => {
    console.log('Сервер запущен на port 3000');
});
