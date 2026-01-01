# 💰 Challenge 6: Decentralized Stablecoin (MyUSD) - Speedrun Ethereum

**Bài tập môn Blockchain:** Xây dựng hệ thống Stablecoin phi tập trung (MyUSD) được bảo chứng bằng ETH, neo giá 1 USD thông qua cơ chế điều chỉnh lãi suất thuật toán và thanh lý vị thế nợ.

**Sinh viên:** 22120165 - Lê Anh Khôi

## 🛠 Tech Stack

- **Framework:** Scaffold-ETH 2
- **Blockchain:** Optimism Sepolia (Testnet)
- **Language:** Solidity (Smart Contract) & TypeScript (Frontend)
- **Core Concepts:** Algorithmic Stablecoin, Over-collateralization (Thế chấp vượt mức), Debt Shares (Cổ phần nợ), Liquidation, Interest Rate Controller, Staking Yield.

## 🌟 Cơ chế hoạt động (System Mechanics)

Dự án mô phỏng mô hình **Single Collateral DAI** (phiên bản đầu của DAI) với các thành phần cốt lõi:

1. **Minting & Collateral (Thế chấp & Phát hành):**

- Người dùng nạp **ETH** làm tài sản đảm bảo để mint (vay) **MyUSD**.
- **Collateral Ratio:** Tỉ lệ thế chấp tối thiểu là **150%**. (Ví dụ: Muốn mint 100 MyUSD cần có 150$ giá trị ETH).

2. **Debt Shares System (Hệ thống Cổ phần Nợ):**

- Thay vì cập nhật số dư nợ liên tục (tốn gas), hệ thống sử dụng cơ chế **Debt Shares**.
- Người dùng nắm giữ "Cổ phần nợ". Tổng nợ thực tế = `Số cổ phần` \* `Tỉ giá (Exchange Rate)`.
- `Exchange Rate` tăng dần theo thời gian dựa trên lãi suất vay (**Borrow Rate**), giúp hệ thống tính lãi suất kép (compound interest) hiệu quả.

3. **Peg Stability (Cơ chế ổn định giá):**

- **Rate Controller:** Tự động điều chỉnh lãi suất để giữ giá MyUSD quanh mức 1$.
- **Borrow Rate (Lãi vay):** Tăng khi giá MyUSD < 1$ (giảm nguồn cung).
- **Savings Rate (Lãi tiết kiệm):** Người dùng stake MyUSD vào `MyUSDStaking` để nhận lãi. Lãi này lấy từ phí vay của người mint. Tăng lãi tiết kiệm giúp kích cầu mua MyUSD khi giá thấp.

4. **Liquidation (Thanh lý):**

- Nếu giá trị ETH giảm làm tỉ lệ an toàn < 150%, vị thế bị đánh dấu là không an toàn.
- Liquidator trả nợ thay cho người dùng và nhận được ETH thế chấp + **10% phần thưởng**.

## 🚀 Hướng dẫn chạy chương trình (How to run)

### 1. Cài đặt (Installation)

Yêu cầu: Node.js (>= 20.17.0) và Yarn.

```bash
git clone https://github.com/theConnectorr/bc-6-stablecoin
cd bc-6-stablecoin
yarn install

```

### 2. Deploy Smart Contract

Triển khai hệ sinh thái gồm 6 contracts: `MyUSD`, `MyUSDEngine`, `DEX`, `Oracle`, `MyUSDStaking`, `RateController`.

```bash
# 1. Tạo ví deployer & Nạp ETH
yarn generate
yarn account

# 2. Deploy (Reset để đảm bảo fresh state)
yarn deploy --network optimismSepolia --reset

```

### 3. Kiểm thử (Testing) & Mô phỏng (Simulation)

Dự án đi kèm các script mô phỏng thị trường để test cơ chế giữ giá (Peg):

```bash
# Chạy Unit Test
yarn test

# (Optional) Chạy bot mô phỏng thị trường
yarn simulate

# (Optional) Chạy bot điều chỉnh lãi suất tự động
yarn interest-rate-controller

```

### 4. Chạy Frontend

```bash
yarn start

```

Truy cập `http://localhost:3000`.

### 5. Verify Contract

```bash
yarn verify --network optimismSepolia

```

## 📸 Minh chứng hoàn thành (Evidence)

### 1. Live Demo

- **Website URL:** https://challenge-myusd-stablecoin.vercel.app
- **MyUSDEngine Contract:** https://sepolia-optimism.etherscan.io/address/0xA62F2Bf952475aE871DB5106Fb19B46c33ff85c5
