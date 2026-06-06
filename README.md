# CSUFT PCB 校园卡

用嘉立创 EDA（立创 EDA 专业版）设计的中南林业科技大学（CSUFT）PCB 校园卡，支持 NFC 读写。

> 详细设计说明见博客：[用嘉立创 EDA 画了一张支持 NFC 的 PCB 校园卡](https://nahs.online/post.html?id=campus-card-pcb)

---

## 功能

- 环形 PCB 铜线圈天线，支持 13.56MHz NFC 通信
- NXP NTAG 系列 NFC 芯片，兼容 ISO/IEC 14443 Type A
- 标准信用卡尺寸（85.60mm × 53.98mm），0.8mm 板厚
- 支持 NDEF 格式数据读写（文本、URL、联系方式等）
- 与学校门禁读卡器兼容

---

## PCB 设计参数

| 参数 | 值 |
|------|-----|
| 外形尺寸 | 85.60mm × 53.98mm |
| 板厚 | 0.8mm |
| 板材 | FR-4 |
| 层数 | 2 层 |
| 表面处理 | HASL 有铅喷锡 |
| 天线频率 | 13.56MHz |
| 设计软件 | 嘉立创 EDA 专业版 |

---

## 目录结构

```
├── 校园卡pcb.eprj          # 嘉立创 EDA 工程文件
├── 下单文件/               # Gerber + BOM + 坐标文件
├── 实物图/                 # PCB 实物照片 + PCB 设计截图
├── .gitignore
├── LICENSE
└── README.md
```

---

## 使用方式

1. 用[嘉立创 EDA](https://lceda.cn/)打开 `校园卡pcb.eprj`
2. 导出 Gerber 文件下单打板，或直接使用 `下单文件/` 目录中的文件
3. 焊接 NXP NTAG 芯片
4. 手机 NFC 或读卡器验证

---

## 作者

**硫氢化钠 (NaHS)** / lql  
中南林业科技大学 (CSUFT)

- GitHub: [@NaHS2](https://github.com/NaHS2)
- 博客: [nahs.online](https://nahs.online)

## License

MIT License
