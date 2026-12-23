# Su dung image Node.js 24 phien ban Alpine
FROM node:24-alpine

# Thiet lap thu muc lam viec trong container
WORKDIR /app

# Sao chep cac file quan ly thu vien
COPY package*.json ./

# Cai dat cac thu vien can thiet
RUN npm ci --omit=dev

# Sao chep ma nguon ung dung
COPY src ./src

# Cau hinh moi truong chay
ENV NODE_ENV=production

# Su dung tai khoan khong co quyen root
USER node

# Khai bao cong cua Auth-service
EXPOSE 5000

# Khoi chay ung dung
CMD ["node", "src/app.js"]