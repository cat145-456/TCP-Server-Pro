# TCP Server Pro

A lightweight multithreaded TCP server written in Python.

## Features

* Multi-client support
* Thread-based connection handling
* Logging system
* Error handling
* Python 3 compatible
* Open Source

## Source Code

```python
import socket
import threading
import logging
from datetime import datetime

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s"
)

HOST = "0.0.0.0"
PORT = 9999
BUFFER_SIZE = 4096

def handle_client(client_socket, client_address):
    logging.info(
        f"New connection: {client_address[0]}:{client_address[1]}"
    )

    try:
        while True:
            data = client_socket.recv(BUFFER_SIZE)

            if not data:
                break

            message = data.decode(
                "utf-8",
                errors="ignore"
            )

            logging.info(
                f"Received from "
                f"{client_address[0]}:{client_address[1]} "
                f"-> {message}"
            )

            response = (
                f"Server ACK | "
                f"Time: {datetime.now().strftime('%H:%M:%S')}"
            )

            client_socket.send(
                response.encode()
            )

    except ConnectionResetError:
        logging.warning(
            f"Client disconnected unexpectedly: "
            f"{client_address}"
        )

    except Exception as e:
        logging.error(
            f"Error: {e}"
        )

    finally:
        client_socket.close()

        logging.info(
            f"Connection closed: {client_address}"
        )

def start_server():
    server = socket.socket(
        socket.AF_INET,
        socket.SOCK_STREAM
    )

    server.setsockopt(
        socket.SOL_SOCKET,
        socket.SO_REUSEADDR,
        1
    )

    server.bind((HOST, PORT))
    server.listen(100)

    logging.info(
        f"Server listening on "
        f"{HOST}:{PORT}"
    )

    try:
        while True:
            client_socket, client_address = (
                server.accept()
            )

            client_thread = threading.Thread(
                target=handle_client,
                args=(
                    client_socket,
                    client_address
                ),
                daemon=True
            )

            client_thread.start()

    except KeyboardInterrupt:
        logging.info(
            "Server stopped by user"
        )

    finally:
        server.close()

if __name__ == "__main__":
    start_server()
```

## Run

```bash
python server.py
```

## Connect

```bash
telnet localhost 9999
```

or

```bash
nc localhost 9999
```

## Example Output

```text
Server ACK | Time: 18:20:55
```

## License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files to deal in the Software without restriction.
