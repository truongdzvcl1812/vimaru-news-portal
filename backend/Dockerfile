# Su dung Node.js 24 Alpine
FROM node:24-alpine

# Thiet lap thu muc lam viec
WORKDIR /app

# Sao chep cac file quan ly thu vien
COPY package*.json ./

# Cai dat thu vien can thiet
RUN npm ci --omit=dev

# Sao chep ma nguon
COPY src ./src

# Sao chep du lieu va cap quyen cho user node
COPY --chown=node:node data ./data

# Cau hinh moi truong production
ENV NODE_ENV=production

# Su dung tai khoan khong co quyen root
USER node

# Khai bao cong Backend
EXPOSE 4000

# Khoi chay Backend
CMD ["node", "src/app.js"]