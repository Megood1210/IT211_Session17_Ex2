Lỗi nằm ở dòng:tokenProvider.validateToken(jwt, null)
Nguyên nhân
-Trong JwtAuthenticationFilter truyền null nên
+Không thể so sánh username
+JWT luôn fail validation