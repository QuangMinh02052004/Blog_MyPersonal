---
title: "Giới thiệu lập trình mạng với Java"
date: 2025-10-08
tags: ["java", "network"]
draft: false
author: "Hoàng Chó"
---

# Giới thiệu lập trình mạng với Java

Lập trình mạng cho phép các ứng dụng giao tiếp với nhau thông qua mạng máy tính. Trong Java, chúng ta có các công cụ mạnh mẽ để xây dựng các ứng dụng mạng như client-server, dịch vụ web, và các giao thức tùy chỉnh.

## 1. Socket Programming

Socket là điểm cuối của kết nối hai chiều giữa hai chương trình. Java cung cấp các lớp trong package `java.net` để làm việc với socket.

### 1.1 Server Socket

```java
import java.io.*;
import java.net.*;

public class SimpleServer {
    public static void main(String[] args) {
        int port = 6666;
        
        try (ServerSocket serverSocket = new ServerSocket(port)) {
            System.out.println("Server đang lắng nghe trên cổng " + port);
            
            Socket clientSocket = serverSocket.accept();
            System.out.println("Client đã kết nối: " + clientSocket.getInetAddress());
            
            // Đọc dữ liệu từ client
            BufferedReader in = new BufferedReader(
                new InputStreamReader(clientSocket.getInputStream()));
            
            String inputLine;
            while ((inputLine = in.readLine()) != null) {
                System.out.println("Nhận từ client: " + inputLine);
                
                // Gửi phản hồi về client
                PrintWriter out = new PrintWriter(
                    clientSocket.getOutputStream(), true);
                out.println("Server đã nhận: " + inputLine);
            }
            
        } catch (IOException e) {
            System.out.println("Lỗi server: " + e.getMessage());
        }
    }
}
```
### 1.2 Client Socket

**Client Socket** là một thành phần quan trọng trong lập trình mạng Java, cho phép ứng dụng của bạn kết nối đến các server khác trên mạng.

#### Tạo kết nối cơ bản

```java
import java.io.*;
import java.net.*;

public class SimpleClient {
    public static void main(String[] args) {
        String host = "localhost";  // **Địa chỉ server**
        int port = 6666;           // **Cổng kết nối**
        
        try (Socket socket = new Socket(host, port)) {
            System.out.println("Đã kết nối đến server " + host + ":" + port);
            
            // **Gửi dữ liệu** đến server
            PrintWriter out = new PrintWriter(
                socket.getOutputStream(), true);
            out.println("Xin chào từ client!");
            
            // **Nhận phản hồi** từ server
            BufferedReader in = new BufferedReader(
                new InputStreamReader(socket.getInputStream()));
            
            String response = in.readLine();
            System.out.println("Phản hồi từ server: " + response);
            
        } catch (IOException e) {
            System.out.println("Lỗi client: " + e.getMessage());
        }
    }
}
