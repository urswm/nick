# nick
nick's first learning deposit
# ==============================================
# CBDB 维护脚本 - VIBE CODING 模式
# 功能：备份 + 查询 + 清洗 + 去重 + 导出
# 作者：XXX | 日期：2026-XX-XX
# ==============================================
import sqlite3
import shutil
import re
import pandas as pd
from datetime import datetime

# 配置
CBDB_PATH = "cbdb_latest.sqlite"
BACKUP_DIR = "./backup/"

# 1. 备份
def backup_cbdb():
    ts = datetime.now().strftime("%Y%m%d_%H%M%S")
    shutil.copy(CBDB_PATH, f"{BACKUP_DIR}cbdb_{ts}.sqlite")
    print("✅ 备份完成")

# 2. 连接数据库
conn = sqlite3.connect(CBDB_PATH)
cur = conn.cursor()

# 3. 数据清洗函数
def clean_name(name):
    if not name: return None
    name = re.sub(r'\s+', '', name)
    return re.sub(r'[^\u4e00-\u9fa5]', '', name)

# 4. 主函数：预览 + 更新
if __name__ == "__main__":
    backup_cbdb()
    # 预览清洗效果
    preview_clean_names()
    # 确认无误后执行更新
    # update_clean_names()
    # 导出数据
    # export_cbdb_data()
    conn.close()
    print("✅ 脚本执行完毕，数据库连接已关闭")
