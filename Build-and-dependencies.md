MindDrop projects utilizes the following projects and they are the essential dependencies you have to install.

The installing is quite easy, simply run

    npm install

at the root directory.

# lowdb

[lowdb](https://github.com/typicode/lowdb) is used to persistently store usage data (recent uploads, preferences) in local disks. It is using the fs modules together with lodash query methods that exposes a wonderfully easy method to read and write small amount of datas.

# Archiver

[node-archiver](https://github.com/archiverjs/node-archiver) is used to zip folders when user want to share a folder. It deploys good compression rate inside the nodejs environment. Currently, the alpha release doesn't support it yet.

# socket-io

[socket-io-client](https://github.com/socketio/socket.io-client) is firstly considered to use in the browser context. However, crash happened frequently because of the separation of context in current version of nw (as issue [#4](https://github.com/buildmind-tech/MindDrop/issues/4) stated). We switched to node context usage now.

# Express and body-parser

[Express](https://github.com/strongloop/express) and its formerly built-in module [body-parser](https://github.com/expressjs/body-parser) is used for local server port opening and http traffic detecting and handling. It is integrated for easy intranet file and message sending.

