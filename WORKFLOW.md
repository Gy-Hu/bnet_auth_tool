# Battle.net Authenticator Tool 使用指南

## 环境准备

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 方式一：已有序列号+还原码+密钥，直接生成 TOTP

```bash
source .venv/bin/activate
python3 -c "
import base64, binascii, json, qrcode
from datetime import datetime, timezone

serial = '你的序列号'          # 例如 XX000000000000
restore_code = '你的还原码'    # 例如 XXXXXXXXXX
device_secret = '你的密钥'     # hex格式，40位字符

secret_bytes = binascii.unhexlify(device_secret)
base32_secret = base64.b32encode(secret_bytes).decode('utf-8').rstrip('=')
totp_url = f'otpauth://totp/Battle.net:{serial}?secret={base32_secret}&issuer=Battle.net&digits=8&algorithm=SHA1&period=30'

print(f'Base32 Secret: {base32_secret}')
print(f'TOTP URL: {totp_url}')

# 保存 JSON 和 QR 码
json.dump({'serial': serial, 'restoreCode': restore_code, 'deviceSecret': device_secret,
           'base32Secret': base32_secret, 'totpUrl': totp_url,
           'timestamp': datetime.now(timezone.utc).isoformat(timespec='seconds')},
          open(f'battlenet_authenticator_{serial}.json', 'w'), indent=4)

qr = qrcode.QRCode(box_size=10, border=4)
qr.add_data(totp_url)
qr.make_image().save(f'battlenet_authenticator_{serial}.png')
print('文件已生成，用验证器 App 扫描 QR 码即可')
"
```

## 方式二：实时生成动态验证码

```bash
pip install pyotp -q
python3 -c "
import pyotp, time
totp = pyotp.TOTP('你的Base32Secret', digits=8, interval=30)
print(f'验证码: {totp.now()}  (剩余 {30 - int(time.time()) % 30}s)')
"
```

## 方式三：交互式菜单（需要 Session Token）

```bash
python3 bnet_auth_tool.py
```

菜单选项：
1. 绑定新验证器（需浏览器登录获取 Session Token）
2. 用序列号+还原码恢复密钥（需 Session Token）
3. 从已保存的 JSON 重建 QR 码
4. 加密 JSON 文件
5. 解密 JSON 文件

## TOTP 配置参数

| 参数 | 值 |
|------|-----|
| 类型 | TOTP |
| 算法 | SHA1 |
| 位数 | **8** |
| 周期 | 30秒 |
