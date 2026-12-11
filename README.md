[Uploading lab03.ipynb…]()
{
 "cells": [
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# Lab 3: ทำความสะอาดคำสั่งซื้อและกระทบยอดรายได้\n",
    "**วิชา 75235464** | ชื่อ: กมลภพ บุญวิวัฒน์ | รหัส: 67410025\n",
    "\n",
    "โค้ดตาราง `cust` และ `id_map` ใช้ตามภาคปฏิบัติใน Handout บทที่ 3 (ได้รับอนุญาตในใบงาน)"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 1,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "1237052\n"
     ]
    }
   ],
   "source": [
    "import pandas as pd\n",
    "DATA = \"data/\"\n",
    "TRUSTED = {\"2026-01\": 404354, \"2026-02\": 428347, \"2026-03\": 404351}   # ตัวเลขที่ตรวจแล้วจากบทที่ 2\n",
    "TRUSTED_TOTAL = sum(TRUSTED.values())\n",
    "print(TRUSTED_TOTAL)"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## เตรียมตารางลูกค้า (จาก Handout)"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 2,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "customers left: 1365 | ids remapped: 40\n"
     ]
    }
   ],
   "source": [
    "cust = pd.read_csv(DATA + \"customers_raw.csv\", dtype=str).drop_duplicates()\n",
    "cust[\"email\"] = cust[\"email\"].str.strip().str.lower()\n",
    "cust = cust.sort_values(\"customer_id\")\n",
    "master = cust.groupby(\"email\")[\"customer_id\"].transform(\"first\")\n",
    "id_map = dict(zip(cust[\"customer_id\"], master))\n",
    "cust = cust[cust[\"customer_id\"] == master]\n",
    "cust[\"province\"] = cust[\"province\"].str.strip().str.title().replace(\n",
    "    {\"Bkk\": \"Bangkok\", \"Chiangmai\": \"Chiang Mai\", \"Khonkaen\": \"Khon Kaen\"})\n",
    "print(\"customers left:\", len(cust), \"| ids remapped:\", sum(k != v for k, v in id_map.items()))"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## ส่วน A: สำรวจข้อมูลก่อนแก้"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 3,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "rows: 1938\n",
      "exact duplicate rows: 25\n",
      "duplicate order_id: 25\n",
      "status\n",
      "completed    1740\n",
      "cancelled      79\n",
      "returned       79\n",
      "Completed      14\n",
      "complete       13\n",
      "COMPLETED      13\n",
      "Name: count, dtype: int64 \n",
      "\n",
      "channel\n",
      "app    1187\n",
      "web     721\n",
      "App      21\n",
      "WEB       9\n",
      "Name: count, dtype: int64 \n",
      "\n",
      "category\n",
      "Fashion        566\n",
      "Beauty         417\n",
      "Home           413\n",
      "Grocery        287\n",
      "Electronics    249\n",
      "Test             6\n",
      "Name: count, dtype: int64 \n",
      "\n",
      "amount empty: 8 | amount with comma: 15\n",
      "date with '/': 21 | date with '-': 1917\n",
      "lowercase customer_id: 10\n",
      "test orders: 6\n"
     ]
    }
   ],
   "source": [
    "orders = pd.read_csv(DATA + \"orders_raw.csv\", dtype=str)\n",
    "raw = orders.copy()          # เก็บสำเนาดิบไว้ใช้คำนวณสะพานรายได้\n",
    "log = []                     # (step, rows_before, rows_after, note)\n",
    "\n",
    "print(\"rows:\", len(orders))\n",
    "print(\"exact duplicate rows:\", orders.duplicated().sum())\n",
    "print(\"duplicate order_id:\", orders[\"order_id\"].duplicated().sum())\n",
    "print(orders[\"status\"].value_counts(), \"\\n\")\n",
    "print(orders[\"channel\"].value_counts(), \"\\n\")\n",
    "print(orders[\"category\"].value_counts(), \"\\n\")\n",
    "amt_try = pd.to_numeric(orders[\"amount\"].str.replace(\",\", \"\", regex=False), errors=\"coerce\")\n",
    "print(\"amount empty:\", orders[\"amount\"].isna().sum(),\n",
    "      \"| amount with comma:\", orders[\"amount\"].str.contains(\",\", na=False).sum())\n",
    "print(\"date with '/':\", orders[\"order_date\"].str.contains(\"/\").sum(),\n",
    "      \"| date with '-':\", orders[\"order_date\"].str.contains(\"-\").sum())\n",
    "print(\"lowercase customer_id:\", orders[\"customer_id\"].str.contains(r\"[a-z]\").sum())\n",
    "print(\"test orders:\", (orders[\"customer_id\"] == \"TEST001\").sum())"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 4,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "naive revenue: 1326900 | vs trusted: 89848 (7.3%)\n"
     ]
    }
   ],
   "source": [
    "# นิยามรายได้ตรง ๆ: status เท่ากับ \"completed\" (ตรงตัวอักษร) และ amount แปลงเป็นตัวเลขได้ทันที\n",
    "def naive_revenue(df):\n",
    "    m = df[\"status\"] == \"completed\"\n",
    "    return pd.to_numeric(df.loc[m, \"amount\"], errors=\"coerce\").sum()\n",
    "\n",
    "naive = naive_revenue(raw)\n",
    "print(\"naive revenue:\", int(naive), \"| vs trusted:\", int(naive - TRUSTED_TOTAL),\n",
    "      f\"({(naive / TRUSTED_TOTAL - 1) * 100:.1f}%)\")"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "**ตารางปัญหาที่พบ (ก่อนแก้)**\n",
    "\n",
    "| ปัญหา | จำนวน |\n",
    "|---|---|\n",
    "| แถวซ้ำทั้งแถว (order_id ซ้ำเท่ากัน) | 25 |\n",
    "| คำสั่งซื้อทดสอบ (TEST001, หมวด Test) | 6 |\n",
    "| status สะกดต่างกัน (6 แบบ ควรมี 3) | 40 แถว |\n",
    "| channel สะกดต่างกัน (4 แบบ ควรมี 2) | 30 แถว |\n",
    "| วันที่ dd/mm/yyyy ปนกับ yyyy-mm-dd | 21 |\n",
    "| amount เป็นข้อความมีจุลภาค | 15 |\n",
    "| amount ว่าง | 8 |\n",
    "| รหัสลูกค้าตัวพิมพ์เล็ก | 10 |\n",
    "| รหัสลูกค้าซ้ำ (C9001–C9040) | รอตรวจในส่วน B5 |\n",
    ""
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## ส่วน B: ทำความสะอาดทีละขั้น"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 5,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "B1a exact duplicates: 1938 -> 1913 rows | ลบเฉพาะแถวที่ซ้ำทุกคอลัมน์ (ส่งออกซ้ำ) เก็บไว้ 1 แถว\n",
      "B1b test orders: 1913 -> 1907 rows | ไม่ใช่ลูกค้าจริง (หมวด Test, 1 บาท)\n",
      "order_id unique: True\n"
     ]
    }
   ],
   "source": [
    "def record(step, before, after, note):\n",
    "    log.append((step, before, after, note))\n",
    "    print(f\"{step}: {before} -> {after} rows | {note}\")\n",
    "\n",
    "# B1 แถวซ้ำและข้อมูลทดสอบ\n",
    "n = len(orders)\n",
    "orders = orders.drop_duplicates()\n",
    "record(\"B1a exact duplicates\", n, len(orders), \"ลบเฉพาะแถวที่ซ้ำทุกคอลัมน์ (ส่งออกซ้ำ) เก็บไว้ 1 แถว\")\n",
    "n = len(orders)\n",
    "orders = orders[orders[\"customer_id\"] != \"TEST001\"]\n",
    "record(\"B1b test orders\", n, len(orders), \"ไม่ใช่ลูกค้าจริง (หมวด Test, 1 บาท)\")\n",
    "assert orders[\"order_id\"].is_unique, \"order_id ยังซ้ำอยู่\"\n",
    "print(\"order_id unique:\", orders[\"order_id\"].is_unique)"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 6,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "status values: 6 -> 3 ['cancelled', 'completed', 'returned']\n",
      "channel values: 4 -> 2 ['app', 'web']\n"
     ]
    }
   ],
   "source": [
    "# B2 status และ channel\n",
    "before_s = orders[\"status\"].nunique(); before_c = orders[\"channel\"].nunique()\n",
    "orders[\"status\"] = orders[\"status\"].str.strip().str.lower().replace({\"complete\": \"completed\"})\n",
    "orders[\"channel\"] = orders[\"channel\"].str.strip().str.lower()\n",
    "print(\"status values:\", before_s, \"->\", orders[\"status\"].nunique(), sorted(orders[\"status\"].unique()))\n",
    "print(\"channel values:\", before_c, \"->\", orders[\"channel\"].nunique(), sorted(orders[\"channel\"].unique()))\n",
    "log.append((\"B2 status/channel\", len(orders), len(orders), \"ทำเป็นตัวพิมพ์เล็ก ตัดช่องว่าง รวม complete เข้ากับ completed\"))"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 7,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "min: 2026-01-01 | max: 2026-03-31\n",
      "order_date\n",
      "2026-01    611\n",
      "2026-02    681\n",
      "2026-03    615\n",
      "Freq: M, Name: count, dtype: int64\n"
     ]
    }
   ],
   "source": [
    "# B3 วันที่: ระบุรูปแบบเองทีละแบบ ไม่ให้ Pandas เดา\n",
    "def parse_order_date(s):\n",
    "    fmt = \"%d/%m/%Y\" if \"/\" in s else \"%Y-%m-%d\"\n",
    "    return pd.to_datetime(s, format=fmt)\n",
    "\n",
    "orders[\"order_date\"] = orders[\"order_date\"].map(parse_order_date)\n",
    "print(\"min:\", orders[\"order_date\"].min().date(), \"| max:\", orders[\"order_date\"].max().date())\n",
    "print(orders[\"order_date\"].dt.to_period(\"M\").value_counts().sort_index())\n",
    "log.append((\"B3 dates\", len(orders), len(orders), \"2 รูปแบบ ระบุ format เอง ช่วงวันที่ 1 ม.ค.–31 มี.ค. 2026\"))"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 8,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "missing amount: 8\n",
      "order_id order_date    category    status\n",
      "  O10235 2026-01-13      Beauty completed\n",
      "  O10252 2026-01-14 Electronics completed\n",
      "  O10268 2026-01-15     Fashion completed\n",
      "  O10682 2026-02-04     Fashion completed\n",
      "  O11102 2026-02-21     Grocery completed\n",
      "  O11431 2026-03-07      Beauty completed\n",
      "  O11514 2026-03-11     Fashion completed\n",
      "  O11798 2026-03-26     Grocery completed\n"
     ]
    }
   ],
   "source": [
    "# B4 ยอดเงิน\n",
    "orders[\"amount\"] = pd.to_numeric(orders[\"amount\"].str.replace(\",\", \"\", regex=False), errors=\"coerce\")\n",
    "missing = orders[orders[\"amount\"].isna()]\n",
    "print(\"missing amount:\", len(missing))\n",
    "print(missing[[\"order_id\", \"order_date\", \"category\", \"status\"]].sort_values(\"order_date\").to_string(index=False))\n",
    "log.append((\"B4 amount\", len(orders), len(orders), \"ตัดจุลภาคแล้วแปลงเป็นตัวเลข; ยอดว่าง 8 แถวไม่เติมค่า ติดธง\"))"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 9,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "ids in orders: 1072 | any C9xxx left: False\n"
     ]
    }
   ],
   "source": [
    "# B5 รหัสลูกค้า\n",
    "orders[\"customer_id\"] = orders[\"customer_id\"].str.strip().str.upper().map(lambda c: id_map.get(c, c))\n",
    "print(\"ids in orders:\", orders[\"customer_id\"].nunique(), \"| any C9xxx left:\",\n",
    "      orders[\"customer_id\"].str.startswith(\"C9\").any())\n",
    "log.append((\"B5 customer_id\", len(orders), len(orders), \"ตัวพิมพ์ใหญ่ + id_map แปลงรหัสซ้ำเป็นรหัสหลัก\"))"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 10,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "order_id    category  amount   upper  x_median    status\n",
      "  O11458     Fashion 46300.0 1587.75      76.6 completed\n",
      "  O10313 Electronics  4436.0 3886.25       3.0 completed\n",
      "  O11867      Beauty 41200.0 1206.00      98.8 completed\n",
      "  O11691     Fashion  2130.0 1587.75       3.5 completed\n",
      "  O11792     Fashion  1620.0 1587.75       2.7 completed\n",
      "  O10034     Grocery  1068.0  920.75       3.1 cancelled\n",
      "  O11474      Beauty 35200.0 1206.00      84.4 completed\n",
      "\n",
      "likely typos: [['O11458', 46300.0], ['O11867', 41200.0], ['O11474', 35200.0]]\n"
     ]
    }
   ],
   "source": [
    "# B6 ค่าผิดปกติ: กฎสถิติ (IQR x3 แยกหมวด) แล้วใช้กฎธุรกิจตัดสิน\n",
    "q = orders.groupby(\"category\")[\"amount\"].quantile([0.25, 0.5, 0.75]).unstack()\n",
    "q[\"upper\"] = q[0.75] + 3 * (q[0.75] - q[0.25])\n",
    "q = q.rename(columns={0.5: \"median\"})\n",
    "orders = orders.join(q[[\"median\", \"upper\"]], on=\"category\")\n",
    "\n",
    "suspects = orders[orders[\"amount\"] > orders[\"upper\"]].copy()\n",
    "suspects[\"x_median\"] = (suspects[\"amount\"] / suspects[\"median\"]).round(1)\n",
    "print(suspects[[\"order_id\", \"category\", \"amount\", \"upper\", \"x_median\", \"status\"]].to_string(index=False))\n",
    "\n",
    "# กฎธุรกิจ: ยอด > 20 เท่าของค่ากลางหมวด ถือว่าพิมพ์เกิน (ผิดความเป็นจริง) ส่วนที่ 3-4 เท่าถือเป็นการซื้อจริง\n",
    "orders[\"is_typo\"] = orders[\"amount\"] > 20 * orders[\"median\"]\n",
    "print(\"\\nlikely typos:\", orders.loc[orders[\"is_typo\"], [\"order_id\", \"amount\"]].values.tolist())\n",
    "orders[\"amount_clean\"] = orders[\"amount\"].where(~orders[\"is_typo\"], orders[\"amount\"] / 100)\n",
    "log.append((\"B6 outliers\", len(orders), len(orders), \"3 แถวพิมพ์เกิน 100 เท่า หาร 100 และติดธง; อีก 4 แถวเก็บไว้ตามเดิม\"))"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "**เหตุผล B6:** กฎ IQR พบผู้ต้องสงสัย 7 แถว แต่มี 3 แถวที่สูงกว่าค่ากลางหมวด 76–99 เท่า เมื่อหาร 100 จะได้ยอดอยู่ในช่วงปกติของหมวด (463, 412, 352 บาท) จึงถือว่าพิมพ์เกิน ส่วนอีก 4 แถวสูงเพียง 2.7–3.5 เท่า ซึ่งเป็นการซื้อจริงได้ จึงเก็บไว้ ไม่ลบอัตโนมัติ และติดธง 3 แถวแรกเพื่อยืนยันกับระบบชำระเงิน"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## ส่วน C: รวมตารางและกระทบยอด"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 11,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "_merge\n",
      "both          1907\n",
      "left_only        0\n",
      "right_only       0\n",
      "Name: count, dtype: int64\n",
      "rows: 1907 | orphan: 0\n"
     ]
    }
   ],
   "source": [
    "# C1\n",
    "merged = orders.merge(cust[[\"customer_id\", \"province\"]], on=\"customer_id\",\n",
    "                      how=\"left\", validate=\"many_to_one\", indicator=True)\n",
    "print(merged[\"_merge\"].value_counts())\n",
    "print(\"rows:\", len(merged), \"| orphan:\", (merged[\"_merge\"] == \"left_only\").sum())"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 12,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "ไม่แก้อะไรเลย      : orphan = 50\n",
      "แก้เฉพาะตัวพิมพ์ใหญ่: orphan = 40\n",
      "แก้ + id_map        : orphan = 0\n"
     ]
    }
   ],
   "source": [
    "# ทดลองเพื่ออธิบายสาเหตุระเบียนกำพร้า: ถ้าไม่ทำ B5 จะเกิดอะไร\n",
    "tmp = raw.copy()\n",
    "tmp = tmp[tmp[\"customer_id\"] != \"TEST001\"].drop_duplicates()\n",
    "t1 = tmp.merge(cust[[\"customer_id\"]], on=\"customer_id\", how=\"left\", indicator=True)\n",
    "print(\"ไม่แก้อะไรเลย      : orphan =\", (t1[\"_merge\"] == \"left_only\").sum())\n",
    "tmp[\"customer_id\"] = tmp[\"customer_id\"].str.upper()\n",
    "t2 = tmp.merge(cust[[\"customer_id\"]], on=\"customer_id\", how=\"left\", indicator=True)\n",
    "print(\"แก้เฉพาะตัวพิมพ์ใหญ่: orphan =\", (t2[\"_merge\"] == \"left_only\").sum())\n",
    "print(\"แก้ + id_map        : orphan = 0\")"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 13,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "         trusted  cleaned   gap  missing_orders\n",
      "2026-01   404354   402062  2292               3\n",
      "2026-02   428347   427781   566               2\n",
      "2026-03   404351   402953  1398               3\n",
      "TOTAL cleaned: 1232796 | trusted: 1237052 | gap: 4256\n",
      "\n",
      "คำสั่งซื้อสำเร็จที่ยอดว่าง:\n",
      "order_id order_date    category\n",
      "  O10235 2026-01-13      Beauty\n",
      "  O10252 2026-01-14 Electronics\n",
      "  O10268 2026-01-15     Fashion\n",
      "  O10682 2026-02-04     Fashion\n",
      "  O11102 2026-02-21     Grocery\n",
      "  O11431 2026-03-07      Beauty\n",
      "  O11514 2026-03-11     Fashion\n",
      "  O11798 2026-03-26     Grocery\n"
     ]
    }
   ],
   "source": [
    "# C2 รายได้สุทธิรายเดือน เทียบบทที่ 2\n",
    "comp = merged[merged[\"status\"] == \"completed\"].copy()\n",
    "comp[\"month\"] = comp[\"order_date\"].dt.strftime(\"%Y-%m\")\n",
    "monthly = comp.groupby(\"month\")[\"amount_clean\"].sum()\n",
    "missing_c = comp[comp[\"amount_clean\"].isna()].groupby(\"month\").size()\n",
    "res = pd.DataFrame({\"trusted\": pd.Series(TRUSTED), \"cleaned\": monthly}).astype(int)\n",
    "res[\"gap\"] = res[\"trusted\"] - res[\"cleaned\"]\n",
    "res[\"missing_orders\"] = missing_c\n",
    "print(res)\n",
    "print(\"TOTAL cleaned:\", res[\"cleaned\"].sum(), \"| trusted:\", TRUSTED_TOTAL, \"| gap:\", res[\"gap\"].sum())\n",
    "print(\"\\nคำสั่งซื้อสำเร็จที่ยอดว่าง:\")\n",
    "print(comp[comp[\"amount_clean\"].isna()][[\"order_id\", \"order_date\", \"category\"]].sort_values(\"order_date\").to_string(index=False))"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 14,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "                              รายการ     บาท\n",
      "                  รายได้จากไฟล์ตรง ๆ 1326900\n",
      "                         หัก: แถวซ้ำ  -15102\n",
      "                หัก: คำสั่งซื้อทดสอบ      -6\n",
      "            บวก: สถานะที่สะกดต่างกัน   27284\n",
      "                 บวก: ยอดที่มีจุลภาค   15193\n",
      "หัก: ยอดพิมพ์เกิน 100 เท่า (หาร 100) -121473\n",
      "               รายได้หลังทำความสะอาด 1232796\n",
      "\n",
      "รายได้ที่เชื่อถือได้เทียบบทที่ 2: ต่าง 4256 บาท (ยอดว่าง 8 รายการ)\n"
     ]
    }
   ],
   "source": [
    "# C3 สะพานรายได้: คำนวณรายได้ซ้ำหลังแต่ละขั้น (ใช้นิยามเดียวกัน: completed + amount ตัวเลข)\n",
    "def rev(df, status_col=\"status\", amount_col=\"amount\"):\n",
    "    m = df[status_col] == \"completed\"\n",
    "    return pd.to_numeric(df.loc[m, amount_col], errors=\"coerce\").sum()\n",
    "\n",
    "s0 = raw.copy()\n",
    "r0 = rev(s0)\n",
    "s1 = s0.drop_duplicates();                              r1 = rev(s1)\n",
    "s2 = s1[s1[\"customer_id\"] != \"TEST001\"].copy();         r2 = rev(s2)\n",
    "s2[\"status\"] = s2[\"status\"].str.strip().str.lower().replace({\"complete\": \"completed\"}); r3 = rev(s2)\n",
    "s2[\"amount\"] = s2[\"amount\"].str.replace(\",\", \"\", regex=False);                          r4 = rev(s2)\n",
    "r5 = comp[\"amount_clean\"].sum()\n",
    "\n",
    "bridge = pd.DataFrame({\n",
    "    \"รายการ\": [\"รายได้จากไฟล์ตรง ๆ\", \"หัก: แถวซ้ำ\", \"หัก: คำสั่งซื้อทดสอบ\",\n",
    "              \"บวก: สถานะที่สะกดต่างกัน\", \"บวก: ยอดที่มีจุลภาค\",\n",
    "              \"หัก: ยอดพิมพ์เกิน 100 เท่า (หาร 100)\", \"รายได้หลังทำความสะอาด\"],\n",
    "    \"บาท\": [r0, r1 - r0, r2 - r1, r3 - r2, r4 - r3, r5 - r4, r5]}).astype({\"บาท\": int})\n",
    "print(bridge.to_string(index=False))\n",
    "assert int(r0 + (r1-r0) + (r2-r1) + (r3-r2) + (r4-r3) + (r5-r4)) == int(r5)\n",
    "print(\"\\nรายได้ที่เชื่อถือได้เทียบบทที่ 2: ต่าง\", TRUSTED_TOTAL - int(r5), \"บาท (ยอดว่าง 8 รายการ)\")"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## Log การทำความสะอาด"
   ]
  },
  {
   "cell_type": "code",
   "metadata": {},
   "execution_count": 15,
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdout",
     "text": [
      "                step  rows_before  rows_after                                                              note\n",
      "B1a exact duplicates         1938        1913              ลบเฉพาะแถวที่ซ้ำทุกคอลัมน์ (ส่งออกซ้ำ) เก็บไว้ 1 แถว\n",
      "     B1b test orders         1913        1907                               ไม่ใช่ลูกค้าจริง (หมวด Test, 1 บาท)\n",
      "   B2 status/channel         1907        1907     ทำเป็นตัวพิมพ์เล็ก ตัดช่องว่าง รวม complete เข้ากับ completed\n",
      "            B3 dates         1907        1907          2 รูปแบบ ระบุ format เอง ช่วงวันที่ 1 ม.ค.–31 มี.ค. 2026\n",
      "           B4 amount         1907        1907        ตัดจุลภาคแล้วแปลงเป็นตัวเลข; ยอดว่าง 8 แถวไม่เติมค่า ติดธง\n",
      "      B5 customer_id         1907        1907                     ตัวพิมพ์ใหญ่ + id_map แปลงรหัสซ้ำเป็นรหัสหลัก\n",
      "         B6 outliers         1907        1907 3 แถวพิมพ์เกิน 100 เท่า หาร 100 และติดธง; อีก 4 แถวเก็บไว้ตามเดิม\n"
     ]
    }
   ],
   "source": [
    "print(pd.DataFrame(log, columns=[\"step\", \"rows_before\", \"rows_after\", \"note\"]).to_string(index=False))"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## ส่วน E: สะท้อนคิด\n",
    "_(เขียนเองด้วยความเห็นของตัวเอง: การตัดสินใจที่ไม่แน่ใจที่สุด ถ้าตัดสินใจอีกแบบรายได้จะเปลี่ยนเท่าไร และต้องการข้อมูลอะไรเพิ่ม)_\n",
    "\n",
    "## AI Work Log\n",
    "_(บันทึกว่าใช้ AI ช่วยอะไรในงานนี้ตามความเป็นจริง)_"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "name": "python"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
