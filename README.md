# five-chess
五子棋
"""
优雅五子棋 - 基于 tkinter 的五子棋游戏
左侧棋盘 + 右侧控制面板布局，纯 Python 标准库实现。
"""

import math
import random
import tkinter as tk
import time

# ==================== 常量定义 ====================
WINDOW_WIDTH  = 800
WINDOW_HEIGHT = 600
WINDOW_TITLE  = "优雅五子棋"

# ---------- 棋盘参数 ----------
BOARD_SIZE   = 15                       # 15×15 棋盘
CELL_SIZE    = 30                       # 每格像素
BOARD_MARGIN = 30                       # 棋盘面内部留白（网格到棋盘面的距离）

GRID_PIXEL  = (BOARD_SIZE - 1) * CELL_SIZE   # 网格线条总跨度: 14×30 = 420
BOARD_FACE  = GRID_PIXEL + 2 * BOARD_MARGIN   # 棋盘面尺寸: 420+60 = 480

# ---------- 木质边框 ----------
FRAME_OUTER = 16   # 最外层深色边框宽
FRAME_INNER = 10   # 内层浅色边框宽
FRAME_TOTAL = FRAME_OUTER + FRAME_INNER       # 边框总厚度: 26

BOARD_TOTAL = BOARD_FACE + 2 * FRAME_TOTAL    # 棋盘含边框总尺寸: 480+52 = 532

# ---------- 布局定位 ----------
RIGHT_PANEL_W = 220                           # 右侧面板宽度
BOARD_AREA_W  = WINDOW_WIDTH - RIGHT_PANEL_W  # 左侧棋盘区域宽度: 580

# 棋盘（含边框）在左侧区域居中
BOARD_X = (BOARD_AREA_W - BOARD_TOTAL) // 2            # = 24
BOARD_Y = (WINDOW_HEIGHT - BOARD_TOTAL) // 2           # = 34

# 右侧面板起始 X 坐标
PANEL_X = BOARD_AREA_W                                  # = 580

# 棋子半径
PIECE_RADIUS = CELL_SIZE // 2 - 2                       # = 13

# ==================== 颜色定义 ====================
COLOR_BG          = "#F5E6CA"   # 浅米色全局背景
COLOR_BOARD_FACE  = "#E8C97A"   # 棋盘面底色（暖木色）
COLOR_GRID_LINE   = "#4A3728"   # 棋盘网格线（深褐色）
COLOR_FRAME_DARK  = "#5C3D1E"   # 外边框深色
COLOR_FRAME_MID   = "#8B6914"   # 外边框中层
COLOR_FRAME_LIGHT = "#C49A3C"   # 内边框浅木色
COLOR_FRAME_HILITE = "#D4AE5E"  # 边框高光线
COLOR_BLACK       = "#2D2D2D"   # 黑子
COLOR_WHITE       = "#F5F5F5"   # 白子
COLOR_HIGHLIGHT   = "#FF5050"   # 最后一步标记
COLOR_SHADOW      = "#808080"   # 棋子阴影
COLOR_TEXT        = "#3C321E"   # 通用文字色
COLOR_TEXT_LIGHT  = "#8B7355"   # 辅助文字色
COLOR_PANEL_BG    = "#EDD9B0"   # 右侧面板底色
COLOR_PANEL_BORDER = "#C49A3C"  # 面板边框
COLOR_BTN_BG      = "#D4AE5E"   # 按钮底色
COLOR_BTN_HOVER   = "#C49A3C"   # 按钮悬停色
COLOR_BTN_TEXT    = "#3C321E"   # 按钮文字色
COLOR_SEPARATOR   = "#C49A3C"   # 分隔线


# ==================== 游戏状态 ====================
class GameState:
    """管理游戏核心状态。"""

    def __init__(self):
        self.board = [[0] * BOARD_SIZE for _ in range(BOARD_SIZE)]
        self.current_player = 1        # 1=黑先, 2=白
        self.winner = 0                # 0=未分胜负, 1=黑胜, 2=白胜
        self.game_over = False
        self.move_history = []
        self.last_move = None
        self.win_line = None           # 获胜五连起止坐标 (r0, c0, r1, c1)
        
        # 计时相关状态
        self.time_limit = 120          # 每步时间限制（秒）
        self.time_start = None         # 当前回合开始时间
        self.timed_out_player = 0      # 超时玩家：0=无, 1=黑, 2=白
        
        # 悔棋次数限制
        self.undo_limit = 3            # 每人悔棋次数限制
        self.black_undo_count = 0      # 黑方已使用悔棋次数
        self.white_undo_count = 0      # 白方已使用悔棋次数

    def reset(self):
        self.board = [[0] * BOARD_SIZE for _ in range(BOARD_SIZE)]
        self.current_player = 1
        self.winner = 0
        self.game_over = False
        self.move_history.clear()
        self.last_move = None
        self.win_line = None
        
        # 重置计时状态
        self.time_start = None
        self.timed_out_player = 0
        
        # 重置悔棋次数
        self.black_undo_count = 0
        self.white_undo_count = 0

    def place_piece(self, row: int, col: int) -> bool:
        if self.game_over or self.board[row][col] != 0:
            return False

        self.board[row][col] = self.current_player
        self.move_history.append((row, col, self.current_player))
        self.last_move = (row, col)

        # 停止当前玩家的计时
        self.time_start = None

        if self.check_win(row, col):
            self.winner = self.current_player
            self.game_over = True
        elif self.is_board_full():
            self.game_over = True
        else:
            # 切换玩家并开始计时
            self.current_player = 3 - self.current_player
            self.time_start = self.get_current_time()

        return True

    def undo(self) -> bool:
        if not self.move_history:
            return False
        
        # 检查当前玩家是否还有悔棋次数
        if self.current_player == 1:  # 黑方要悔棋
            if self.black_undo_count >= self.undo_limit:
                return False  # 黑方悔棋次数已用完
            self.black_undo_count += 1
        else:  # 白方要悔棋
            if self.white_undo_count >= self.undo_limit:
                return False  # 白方悔棋次数已用完
            self.white_undo_count += 1

        row, col, player = self.move_history.pop()
        self.board[row][col] = 0
        self.current_player = player
        self.last_move = self.move_history[-1][:2] if self.move_history else None
        self.winner = 0
        self.game_over = False
        self.win_line = None
        self.timed_out_player = 0
        
        # 重置当前玩家的计时器（因为要重新开始他的回合）
        self.time_start = self.get_current_time()
        
        return True

    def check_win(self, row: int, col: int) -> bool:
        """四方向扫描五连。胜出时将连线起止坐标存入 win_line。"""
        player = self.board[row][col]
        directions = [(0, 1), (1, 0), (1, 1), (1, -1)]

        for dr, dc in directions:
            # 正方向延伸
            r1, c1 = row, col
            while (0 <= r1 + dr < BOARD_SIZE and 0 <= c1 + dc < BOARD_SIZE
                   and self.board[r1 + dr][c1 + dc] == player):
                r1 += dr
                c1 += dc
            # 反方向延伸
            r0, c0 = row, col
            while (0 <= r0 - dr < BOARD_SIZE and 0 <= c0 - dc < BOARD_SIZE
                   and self.board[r0 - dr][c0 - dc] == player):
                r0 -= dr
                c0 -= dc
            # 该方向连子数 = |r1 - r0| + |c1 - c0| + 1
            if max(abs(r1 - r0), abs(c1 - c0)) + 1 >= 5:
                self.win_line = (r0, c0, r1, c1)  # 记录获胜连线起止坐标
                return True
        return False

    def is_board_full(self) -> bool:
        for row in self.board:
            if 0 in row:
                return False
        return True

    def get_current_time(self):
        """获取当前时间（秒），用于计时。"""
        import time
        return time.time()

    def get_elapsed_time(self) -> int:
        """计算从 time_start 到现在经过的秒数。"""
        if self.time_start is None:
            return 0
        return int(self.get_current_time() - self.time_start)

    def check_timeout(self) -> bool:
        """检查当前玩家是否超时，超时则判负。"""
        if self.game_over or self.time_start is None:
            return False
            
        elapsed = self.get_elapsed_time()
        if elapsed > self.time_limit:
            # 当前玩家超时，对方获胜
            self.winner = 3 - self.current_player
            self.game_over = True
            self.timed_out_player = self.current_player
            return True
        return False

    def get_current_player_time(self) -> int:
        """获取当前玩家的剩余时间（秒）。"""
        if self.time_start is None:
            return self.time_limit
        else:
            elapsed = self.get_elapsed_time()
            return max(0, self.time_limit - elapsed)




# ==================== 游戏界面 ====================
class GomokuApp:
    """五子棋主界面：左侧棋盘 + 右侧控制面板。"""

    def __init__(self):
        self.root = tk.Tk()
        self.root.title(WINDOW_TITLE)
        self.root.geometry(f"{WINDOW_WIDTH}x{WINDOW_HEIGHT}")
        self.root.resizable(False, False)
        self.root.configure(bg=COLOR_BG)

        self.game = GameState()

        # ----- 全屏画布，用于棋盘绘制 -----
        self.canvas = tk.Canvas(
            self.root,
            width=WINDOW_WIDTH, height=WINDOW_HEIGHT,
            bg=COLOR_BG, highlightthickness=0,
        )
        self.canvas.place(x=0, y=0)

        # ----- 右侧面板（用 Frame 承载按钮等组件） -----
        self._build_right_panel()
        self.panel_frame.place_forget()   # 菜单阶段隐藏面板

        # ----- 事件绑定 -----
        self.canvas.bind("<Button-1>", self.on_click)
        self.canvas.bind("<Motion>", self.on_mouse_move)
        self.root.bind("<KeyPress-r>", lambda e: self.reset_game())
        self.root.bind("<KeyPress-R>", lambda e: self.reset_game())
        self.root.bind("<KeyPress-u>", lambda e: self.undo_move())
        self.root.bind("<KeyPress-U>", lambda e: self.undo_move())
        self.root.bind("<Escape>", lambda e: self.root.destroy())

        self.hover_pos = None
        self._toast_text = ""            # toast 提示文字
        self._toast_after_id = None      # toast 定时器 ID
        self.ai_mode = False             # 是否人机对战模式
        self.player_color = 1            # 玩家执子颜色: 1=黑(先手), 2=白(后手)
        self.ai_difficulty = 2           # AI 难度: 1=低, 2=中, 3=高
        self._pending_ai_mode = False    # 选模式后暂存，等颜色选择完后使用
        self._pending_player_color = 1   # 选颜色后暂存
        self._ai_after_id = None         # AI 延迟落子定时器 ID

        # 菜单/游戏阶段 & 动画
        self._phase = "menu"                    # "menu" | "color_select" |
                                                 # "difficulty_select" | "game" |
                                                 # "anim_to_game" | "anim_to_menu"
        self._menu_items = []                   # 菜单全部画布元素 ID 列表
        self._menu_bg_ids = []                  # 菜单背景元素 ID（不随 hover 变化）
        self._menu_card_ids = [[], []]          # 两张卡片各自元素 ID
        self._menu_hover = None                 # 菜单当前悬停卡片: 0=双人, 1=人机, None
        self._menu_card_bounds = []             # 菜单卡片边界列表

        # 颜色选择界面
        self._color_sel_ids = []                # 颜色选择界面全部画布元素 ID
        self._color_bg_ids = []                 # 颜色选择背景元素 ID
        self._color_card_ids = [[], []]         # 颜色选择两张卡片各自元素 ID
        self._color_hover = None                # 颜色选择悬停卡片: 0=黑, 1=白, None
        self._color_card_bounds = []            # 颜色选择卡片边界列表

        # 难度选择界面（仅人机模式）
        self._diff_sel_ids = []                 # 难度选择界面全部画布元素 ID
        self._diff_bg_ids = []                  # 难度选择背景元素 ID
        self._diff_card_ids = [[], [], []]      # 难度选择三张卡片各自元素 ID
        self._diff_hover = None                 # 难度选择悬停卡片: 0=低, 1=中, 2=高
        self._diff_card_bounds = []             # 难度选择卡片边界列表

        # 胜利界面"挑战下一难度"按钮
        self._victory_btn_bounds = None        # (x0, y0, x1, y1) 或 None
        self._victory_btn_hover = False        # 是否悬停在按钮上

        # 动画
        self._anim_frame = 0                    # 动画帧计数
        self._anim_after_id = None              # 动画定时器 ID
        self._anim_step_dy = 0                  # 动画每帧位移量
        self._anim_target_ai = False            # 动画目标 AI 模式
        self._return_btn_rect = (0, 0, 0, 0)   # 返回按钮边界

        # 计时器相关
        self._timer_after_id = None            # 计时器定时器 ID
        self._last_timer_update = 0            # 上次计时器更新时间

        self.draw_all()

    # ==================== 右侧面板构建 ====================

    def _build_right_panel(self):
        """构建右侧控制面板：信息区 + 按钮区。"""
        pw = RIGHT_PANEL_W - 20
        ph = WINDOW_HEIGHT - 20

        # --- 面板容器 Frame ---
        self.panel_frame = tk.Frame(
            self.root,
            bg=COLOR_PANEL_BG,
            width=RIGHT_PANEL_W - 10,
            height=ph,
            highlightbackground=COLOR_PANEL_BORDER,
            highlightthickness=2,
        )
        self.panel_frame.place(x=PANEL_X + 5, y=10)
        self.panel_frame.pack_propagate(False)

        # ========== 第一行：标题 ==========
        tk.Label(
            self.panel_frame, text="♟ 优雅五子棋",
            font=("Microsoft YaHei", 16, "bold"),
            fg=COLOR_TEXT, bg=COLOR_PANEL_BG,
        ).pack(pady=(20, 5))

        # ========== 分隔线 ==========
        self._panel_sep(pw, 6)

        # ========== 第二行：对战模式 ==========
        self.mode_frame = tk.Frame(self.panel_frame, bg=COLOR_PANEL_BG)
        self.mode_frame.pack(pady=(8, 2))
        self.mode_dot = tk.Label(
            self.mode_frame, text="●", font=("Microsoft YaHei", 10),
            fg="#6B8E23", bg=COLOR_PANEL_BG,
        )
        self.mode_dot.pack(side="left", padx=(0, 4))
        self.mode_label = tk.Label(
            self.mode_frame, text="双人对战",
            font=("Microsoft YaHei", 12, "bold"),
            fg="#6B8E23", bg=COLOR_PANEL_BG,
        )
        self.mode_label.pack(side="left")

        # ========== 第三行：当前回合 ==========
        self._panel_sep(pw, 10)

        self.turn_frame = tk.Frame(self.panel_frame, bg=COLOR_PANEL_BG)
        self.turn_frame.pack(pady=(8, 2))
        # 颜色圆点指示器
        self.turn_indicator = tk.Canvas(
            self.turn_frame, width=18, height=18,
            bg=COLOR_PANEL_BG, highlightthickness=0,
        )
        self.turn_indicator.pack(side="left", padx=(0, 6))
        # 回合文字
        self.turn_label = tk.Label(
            self.turn_frame, text="",
            font=("Microsoft YaHei", 13, "bold"),
            fg=COLOR_TEXT, bg=COLOR_PANEL_BG,
        )
        self.turn_label.pack(side="left")

        # ========== 第四行：计时器显示 ==========
        self._panel_sep(pw, 8)

        self.timer_frame = tk.Frame(self.panel_frame, bg=COLOR_PANEL_BG)
        self.timer_frame.pack(pady=(6, 2))

        # 黑方计时器
        self.black_time_label = tk.Label(
            self.timer_frame, text="黑方: 等待中",
            font=("Microsoft YaHei", 11, "bold"),
            fg=COLOR_TEXT, bg=COLOR_PANEL_BG,
        )
        self.black_time_label.pack(anchor="w", padx=(20, 0))

        # 白方计时器
        self.white_time_label = tk.Label(
            self.timer_frame, text="白方: 等待中",
            font=("Microsoft YaHei", 11, "bold"),
            fg=COLOR_TEXT, bg=COLOR_PANEL_BG,
        )
        self.white_time_label.pack(anchor="w", padx=(20, 0))

        # 当前回合计时器
        self.current_timer_label = tk.Label(
            self.panel_frame, text="黑方回合: 02:00",
            font=("Microsoft YaHei", 10),
            fg="#2E7D32", bg=COLOR_PANEL_BG,
        )
        self.current_timer_label.pack(pady=3)

        # 步数显示
        self.move_count_label = tk.Label(
            self.panel_frame, text="步数: 0",
            font=("Microsoft YaHei", 10),
            fg=COLOR_TEXT_LIGHT, bg=COLOR_PANEL_BG,
        )
        self.move_count_label.pack(pady=3)

        # 悔棋次数显示
        self.undo_count_label = tk.Label(
            self.panel_frame, text="悔棋: 黑方3次 白方3次",
            font=("Microsoft YaHei", 10),
            fg=COLOR_TEXT_LIGHT, bg=COLOR_PANEL_BG,
        )
        self.undo_count_label.pack(pady=3)

        # ========== 第四行：操作按钮（Canvas 圆角按钮） ==========
        self._panel_sep(pw, 8)

        self._btn_cnt = 3                           # 按钮数量
        btn_w, btn_h, btn_r = 156, 38, 10           # 宽、高、圆角半径
        gap = 12                                     # 按钮间距
        self._btn_canvas_w = pw - 40                 # 按钮区画布宽度
        self._btn_canvas_h = self._btn_cnt * (btn_h + gap) + 6  # 按钮区高度
        self.btn_canvas = tk.Canvas(
            self.panel_frame,
            width=self._btn_canvas_w, height=self._btn_canvas_h,
            bg=COLOR_PANEL_BG, highlightthickness=0, cursor="hand2",
        )
        self.btn_canvas.pack(pady=2)

        btn_x = (self._btn_canvas_w - btn_w) // 2

        self._btn_labels = ["再来一局", "悔棋", "退出游戏"]
        self._btn_cmds = [self.reset_game, self.undo_move, self.root.destroy]

        self._btn_rects = {}     # btn_index -> canvas item ids
        self._btn_texts = {}     # btn_index -> text canvas id
        self._btn_actions = {}   # btn_index -> callback
        self._btn_hovered = {}   # btn_index -> bool
        self._btn_colors = {
            "normal": "#8B6914",
            "hover":  "#C49A3C",
            "text":   "#FFFFFF",
            "shadow": "#5C3D1E",
        }

        for i in range(self._btn_cnt):
            y0 = i * (btn_h + gap) + 4
            y1 = y0 + btn_h
            self._btn_actions[i] = self._btn_cmds[i]
            self._btn_hovered[i] = False
            self._draw_btn(i, btn_x, y0, btn_x + btn_w, y1,
                           btn_r, self._btn_labels[i], hover=False)

        # 绑定鼠标事件
        self.btn_canvas.bind("<Button-1>", self._on_btn_click)
        self.btn_canvas.bind("<Motion>", self._on_btn_motion)
        self.btn_canvas.bind("<Leave>", self._on_btn_leave)

        # ========== 底线：操作提示 ==========
        self._panel_sep(pw, 10)

        hint_lines = [
            "鼠标左键 — 落子",
            "U — 悔棋",
            "R — 再来一局",
            "ESC — 退出",
        ]
        for line in hint_lines:
            tk.Label(
                self.panel_frame, text=line,
                font=("Microsoft YaHei", 9),
                fg=COLOR_TEXT_LIGHT, bg=COLOR_PANEL_BG,
            ).pack(anchor="w", padx=28)

    def _panel_sep(self, pw: int, pady: int = 6):
        """面板分隔线。"""
        tk.Frame(
            self.panel_frame, height=1,
            bg=COLOR_SEPARATOR, width=pw - 40,
        ).pack(pady=pady)

    # ==================== 圆角按钮 ====================

    def _draw_btn(self, idx: int, x0: int, y0: int, x1: int, y1: int,
                  r: int, label: str, hover: bool):
        """在 btn_canvas 上绘制一个圆角矩形按钮。"""
        c = self.btn_canvas
        # 清除旧元素
        for old_id in self._btn_rects.get(idx, []):
            c.delete(old_id)
        old_text = self._btn_texts.get(idx)
        if old_text:
            c.delete(old_text)

        colors = self._btn_colors
        fill_c = colors["hover"] if hover else colors["normal"]

        ids = []

        # -- 阴影 --
        so = 2
        ids.append(c.create_polygon(
            self._round_rect_coords(x0 + so, y0 + so, x1 + so, y1 + so, r),
            fill=colors["shadow"], outline="", smooth=True,
        ))

        # -- 主体 --
        ids.append(c.create_polygon(
            self._round_rect_coords(x0, y0, x1, y1, r),
            fill=fill_c, outline="", smooth=True,
        ))

        # -- 顶部高光线 --
        c.create_line(
            x0 + r, y0 + 2, x1 - r, y0 + 2,
            fill="#D4AE5E", width=1,
        )

        # -- 文字 --
        cx, cy = (x0 + x1) // 2, (y0 + y1) // 2
        tid = c.create_text(
            cx, cy, text=label,
            fill=colors["text"],
            font=("Microsoft YaHei", 12, "bold"),
            anchor="center",
        )
        # 文字下移 1px 模拟立体感
        c.coords(tid, cx, cy + 1)

        self._btn_rects[idx] = ids
        self._btn_texts[idx] = tid

    @staticmethod
    def _round_rect_coords(x0: int, y0: int, x1: int, y1: int, r: int):
        """生成圆角矩形的多边形顶点列表（用于 create_polygon）。"""
        pts = []
        pts.extend([(x0 + r, y0), (x1 - r, y0)])
        # 右上角
        for deg in range(0, 91, 10):
            rad = math.radians(deg)
            pts.append((x1 - r + r * math.cos(rad), y0 + r - r * math.sin(rad)))
        pts.extend([(x1, y0 + r), (x1, y1 - r)])
        # 右下角
        for deg in range(90, 181, 10):
            rad = math.radians(deg)
            pts.append((x1 - r + r * math.cos(rad), y1 - r - r * math.sin(rad)))
        pts.extend([(x1 - r, y1), (x0 + r, y1)])
        # 左下角
        for deg in range(180, 271, 10):
            rad = math.radians(deg)
            pts.append((x0 + r + r * math.cos(rad), y1 - r - r * math.sin(rad)))
        pts.extend([(x0, y1 - r), (x0, y0 + r)])
        # 左上角
        for deg in range(270, 361, 10):
            rad = math.radians(deg)
            pts.append((x0 + r + r * math.cos(rad), y0 + r - r * math.sin(rad)))
        return pts

    def _hit_btn(self, mx: int, my: int):
        """检测鼠标 (mx, my) 命中了哪个按钮，返回按钮索引或 None。"""
        btn_w, btn_h = 156, 38
        gap = 12
        btn_x = (self._btn_canvas_w - btn_w) // 2
        for i in range(self._btn_cnt):
            y0 = i * (btn_h + gap) + 4
            y1 = y0 + btn_h
            if btn_x <= mx <= btn_x + btn_w and y0 <= my <= y1:
                return i
        return None

    def _on_btn_motion(self, event):
        """鼠标在按钮区移动，处理悬浮切换。"""
        hit = self._hit_btn(event.x, event.y)
        for i in range(self._btn_cnt):
            should_hover = (i == hit)
            if self._btn_hovered[i] != should_hover:
                self._btn_hovered[i] = should_hover
                self._redraw_btn(i, should_hover)

    def _on_btn_leave(self, event):
        """鼠标离开按钮区，全部恢复普通状态。"""
        for i in range(self._btn_cnt):
            if self._btn_hovered[i]:
                self._btn_hovered[i] = False
                self._redraw_btn(i, False)

    def _on_btn_click(self, event):
        """点击按钮时触发对应回调。"""
        hit = self._hit_btn(event.x, event.y)
        if hit is not None:
            self._btn_actions[hit]()

    def _redraw_btn(self, idx: int, hover: bool):
        """重绘指定按钮（切换悬浮/普通状态）。"""
        btn_w, btn_h = 156, 38
        gap = 12
        btn_x = (self._btn_canvas_w - btn_w) // 2
        y0 = idx * (btn_h + gap) + 4
        self._draw_btn(idx, btn_x, y0, btn_x + btn_w, y0 + btn_h,
                       10, self._btn_labels[idx], hover)

    # ==================== 主菜单 ====================

    def _draw_menu(self):
        """绘制模式选择主菜单：背景 + 卡片。"""
        c = self.canvas
        W, H = WINDOW_WIDTH, WINDOW_HEIGHT
        BAW = BOARD_AREA_W

        # 初始化 ID 存储
        self._menu_bg_ids = []
        self._menu_card_ids = [[], []]

        # ---- 背景 ----
        self._draw_menu_bg(c, W, H, BAW)
        # ---- 卡片 ----
        self._draw_menu_cards(c, BAW)

        # 合并全部 ID
        self._menu_items = (
            list(self._menu_bg_ids) +
            list(self._menu_card_ids[0]) +
            list(self._menu_card_ids[1])
        )

        # 统一加 "menu" 标签，用于动画批量移动
        for tid in self._menu_items:
            self.canvas.itemconfig(tid, tags=("menu",))

    def _draw_menu_bg(self, c, W: int, H: int, BAW: int):
        """菜单背景：标题 / 装饰 / 右侧区域，不随 hover 变化。"""
        ids = self._menu_bg_ids

        # ---- 全屏背景 ----
        ids.append(c.create_rectangle(0, 0, W, H, fill="#2C1810", outline=""))

        # ---- 细横纹质感（仅左侧区域）----
        for i in range(24):
            alpha = 10 + i % 4
            ids.append(c.create_rectangle(
                0, i * (H // 24), BAW, (i + 1) * (H // 24),
                fill=f"#{alpha:02x}{alpha-2:02x}{alpha-4:02x}",
                outline="",
            ))

        # ---- 棋盘格花纹装饰（左侧区域）----
        gs = 40
        for r in range(0, H + gs, gs):
            for col in range(0, BAW + gs, gs):
                if (r // gs + col // gs) % 2 == 0:
                    ids.append(c.create_rectangle(
                        col, r, col + gs, r + gs,
                        fill="#3C2012", outline="", stipple="gray50",
                    ))

        # ---- 标题 ----
        ids.append(c.create_text(
            BAW // 2, 68, text="♟ 五 子 棋",
            fill="#E8C97A",
            font=("Microsoft YaHei", 34, "bold"),
            anchor="center",
        ))

        # 装饰线
        ids.append(c.create_line(
            BAW // 2 - 90, 100, BAW // 2 + 90, 100,
            fill="#C49A3C", width=2,
        ))

        # 副标题
        ids.append(c.create_text(
            BAW // 2, 130, text="请选择对战模式",
            fill="#B8926A",
            font=("Microsoft YaHei", 13),
            anchor="center",
        ))

        # 底部提示
        ids.append(c.create_text(
            BAW // 2, H - 34,
            text="点击卡片选择模式开始游戏",
            fill="#5C3D1E",
            font=("Microsoft YaHei", 11),
            anchor="center",
        ))

        # ---- 右侧：装饰区域 ----
        self._draw_menu_right_side(c, ids)

    def _draw_menu_cards(self, c, BAW: int):
        """绘制/重绘两张模式卡片（hover 时只调用此方法）。"""
        # 删除旧卡片元素
        for idx in (0, 1):
            for tid in self._menu_card_ids[idx]:
                try:
                    self.canvas.delete(tid)
                except tk.TclError:
                    pass
            self._menu_card_ids[idx].clear()

        card_w, card_h = 200, 180
        card_y = 170
        gap = 36
        total_w = card_w * 2 + gap
        left_x = (BAW - total_w) // 2

        self._menu_card_bounds = []

        for idx, (icon_text, title, desc) in enumerate([
            ("⚔", "双人对战", "两位玩家在同一设备上\n轮流落子，攻防对决"),
            ("♚", "人机对战", "挑战 AI 算法\n你执黑先行，AI 执白应对"),
        ]):
            cx0 = left_x + idx * (card_w + gap)
            cy0 = card_y
            cx1 = cx0 + card_w
            cy1 = cy0 + card_h
            self._menu_card_bounds.append((cx0, cy0, cx1, cy1))

            is_hover = (self._menu_hover == idx)
            card_fill = "#5C3A1C" if is_hover else "#3C2A1A"
            card_outline = "#C49A3C" if is_hover else "#5C3D1E"
            card_ow = 2 if is_hover else 1

            ids = self._menu_card_ids[idx]

            # 卡片阴影
            so = 4
            ids.append(c.create_rectangle(
                cx0 + so, cy0 + so, cx1 + so, cy1 + so,
                fill="#1A0E08", outline="",
            ))

            # 卡片主体
            ids.append(c.create_rectangle(
                cx0, cy0, cx1, cy1,
                fill=card_fill, outline=card_outline, width=card_ow,
            ))

            # 顶部金色装饰条（hover 高亮）
            if is_hover:
                ids.append(c.create_rectangle(
                    cx0, cy0, cx1, cy0 + 4,
                    fill="#C49A3C", outline="",
                ))

            # 图标圆形背景
            icon_r = 26
            icon_cx = (cx0 + cx1) // 2
            icon_cy = cy0 + 44
            ids.append(c.create_oval(
                icon_cx - icon_r, icon_cy - icon_r,
                icon_cx + icon_r, icon_cy + icon_r,
                fill="#6B3A1F", outline="#8B6914", width=1,
            ))

            # 图标文字
            ids.append(c.create_text(
                icon_cx, icon_cy,
                text=icon_text,
                fill="#E8C97A",
                font=("Microsoft YaHei", 22),
                anchor="center",
            ))

            # 模式标题
            ids.append(c.create_text(
                icon_cx, cy0 + 95,
                text=title,
                fill="#FFE0B2" if is_hover else "#D4AE5E",
                font=("Microsoft YaHei", 15, "bold"),
                anchor="center",
            ))

            # 描述文字
            ids.append(c.create_text(
                icon_cx, cy0 + 138,
                text=desc,
                fill="#B8926A",
                font=("Microsoft YaHei", 10),
                anchor="center",
                justify="center",
            ))

        # 卡片元素也加 "menu" 标签
        for idx in (0, 1):
            for tid in self._menu_card_ids[idx]:
                self.canvas.itemconfig(tid, tags=("menu",))

    def _draw_menu_right_side(self, c, ids):
        """在右侧面板区域绘制装饰性内容，无功能交互。"""
        px = BOARD_AREA_W   # 580
        W, H = WINDOW_WIDTH, WINDOW_HEIGHT
        rw = W - px         # 右侧区域宽度 ≈ 220

        # ---- 右侧背景微妙渐变 ----
        for i in range(12):
            shade = 38 + i * 2
            ids.append(c.create_rectangle(
                px, i * (H // 12), W, (i + 1) * (H // 12),
                fill=f"#{shade:02x}{shade-8:02x}{shade//2:02x}",
                outline="",
            ))

        # ---- 垂直分隔线 ----
        ids.append(c.create_line(
            px, 30, px, H - 30,
            fill="#5C3A1C", width=1,
        ))
        ids.append(c.create_line(
            px + 1, 40, px + 1, H - 40,
            fill="#3C2012", width=1,
        ))

        # ---- 右侧竖向标题 ----
        rcx = px + rw // 2
        ids.append(c.create_text(
            rcx, 340,
            text="G\nO\nB\nA\nN\nG",
            fill="#4A3020",
            font=("Microsoft YaHei", 16, "bold"),
            anchor="center",
            justify="center",
        ))

        # ---- 装饰棋子图案 ----
        # 大号黑子
        ids.append(c.create_oval(
            rcx - 14, 430, rcx + 14, 458,
            fill="#2D2D2D", outline="#555", width=1,
        ))
        ids.append(c.create_oval(
            rcx - 5, 434, rcx - 1, 440,
            fill="#FFF", outline="",
        ))

        # 大号白子
        ids.append(c.create_oval(
            rcx - 14, 470, rcx + 14, 498,
            fill="#F5F5F5", outline="#BBB", width=1,
        ))
        ids.append(c.create_oval(
            rcx - 5, 474, rcx - 1, 480,
            fill="#FFF", outline="",
        ))

        # ---- 底部装饰线 ----
        ids.append(c.create_line(
            px + 20, H - 60, W - 20, H - 60,
            fill="#4A3020", width=1,
        ))

        # 版本号
        ids.append(c.create_text(
            rcx, H - 40,
            text="v1.0",
            fill="#4A3020",
            font=("Microsoft YaHei", 9),
            anchor="center",
        ))

    def _hit_menu_card(self, mx: int, my: int):
        """检测鼠标命中了哪个菜单卡片，返回索引或 None。"""
        for idx, (x0, y0, x1, y1) in enumerate(self._menu_card_bounds):
            if x0 <= mx <= x1 and y0 <= my <= y1:
                return idx
        return None

    # ==================== 颜色选择界面 ====================

    def _draw_color_select(self):
        """绘制执黑/执白颜色选择界面。"""
        c = self.canvas
        W, H = WINDOW_WIDTH, WINDOW_HEIGHT
        BAW = BOARD_AREA_W

        self._color_bg_ids = []
        self._color_card_ids = [[], []]
        self._color_hover = None

        # ---- 背景 ----#
        self._draw_color_select_bg(c, W, H, BAW)
        # ---- 卡片 ----#
        self._draw_color_select_cards(c, BAW)

        # 合并全部 ID
        self._color_sel_ids = (
            list(self._color_bg_ids) +
            list(self._color_card_ids[0]) +
            list(self._color_card_ids[1])
        )

        # 统一加 "color_sel" 标签，用于动画批量移动
        for tid in self._color_sel_ids:
            self.canvas.itemconfig(tid, tags=("color_sel",))

    def _draw_color_select_bg(self, c, W: int, H: int, BAW: int):
        """颜色选择界面背景。"""
        ids = self._color_bg_ids

        # ---- 全屏背景 ----#
        ids.append(c.create_rectangle(0, 0, W, H, fill="#2C1810", outline=""))

        # ---- 细横纹质感（仅左侧区域）----#
        for i in range(24):
            alpha = 10 + i % 4
            ids.append(c.create_rectangle(
                0, i * (H // 24), BAW, (i + 1) * (H // 24),
                fill=f"#{alpha:02x}{alpha-2:02x}{alpha-4:02x}",
                outline="",
            ))

        # ---- 棋盘格花纹装饰（左侧区域）----#
        gs = 40
        for r in range(0, H + gs, gs):
            for col in range(0, BAW + gs, gs):
                if (r // gs + col // gs) % 2 == 0:
                    ids.append(c.create_rectangle(
                        col, r, col + gs, r + gs,
                        fill="#3C2012", outline="", stipple="gray50",
                    ))

        # ---- 标题 ----#
        ids.append(c.create_text(
            BAW // 2, 68, text="♟ 选择执子颜色",
            fill="#E8C97A",
            font=("Microsoft YaHei", 34, "bold"),
            anchor="center",
        ))

        # 装饰线
        ids.append(c.create_line(
            BAW // 2 - 90, 100, BAW // 2 + 90, 100,
            fill="#C49A3C", width=2,
        ))

        # 副标题
        ids.append(c.create_text(
            BAW // 2, 130, text="黑棋先行 · 请选择你的颜色",
            fill="#B8926A",
            font=("Microsoft YaHei", 13),
            anchor="center",
        ))

        # 底部提示
        ids.append(c.create_text(
            BAW // 2, H - 34,
            text="点击卡片选择执子颜色",
            fill="#5C3D1E",
            font=("Microsoft YaHei", 11),
            anchor="center",
        ))

        # ---- 右侧：装饰区域（复用菜单装饰）----#
        self._draw_menu_right_side(c, ids)

    def _draw_color_select_cards(self, c, BAW: int):
        """绘制/重绘两张颜色选择卡片（hover 时只调用此方法）。"""
        # 删除旧卡片元素
        for idx in (0, 1):
            for tid in self._color_card_ids[idx]:
                try:
                    self.canvas.delete(tid)
                except tk.TclError:
                    pass
            self._color_card_ids[idx].clear()

        card_w, card_h = 200, 180
        card_y = 170
        gap = 36
        total_w = card_w * 2 + gap
        left_x = (BAW - total_w) // 2

        self._color_card_bounds = []

        for idx, (piece_color, piece_ol, title, desc) in enumerate([
            (COLOR_BLACK, "#555555", "执黑先行", "你执黑子\n先手落子，抢占先机"),
            (COLOR_WHITE, "#BBBBBB", "执白后手", "你执白子\n后手应对，稳健破局"),
        ]):
            cx0 = left_x + idx * (card_w + gap)
            cy0 = card_y
            cx1 = cx0 + card_w
            cy1 = cy0 + card_h
            self._color_card_bounds.append((cx0, cy0, cx1, cy1))

            is_hover = (self._color_hover == idx)
            card_fill = "#5C3A1C" if is_hover else "#3C2A1A"
            card_outline = "#C49A3C" if is_hover else "#5C3D1E"
            card_ow = 2 if is_hover else 1

            ids = self._color_card_ids[idx]

            # 卡片阴影
            so = 4
            ids.append(c.create_rectangle(
                cx0 + so, cy0 + so, cx1 + so, cy1 + so,
                fill="#1A0E08", outline="",
            ))

            # 卡片主体
            ids.append(c.create_rectangle(
                cx0, cy0, cx1, cy1,
                fill=card_fill, outline=card_outline, width=card_ow,
            ))

            # 顶部金色装饰条（hover 高亮）
            if is_hover:
                ids.append(c.create_rectangle(
                    cx0, cy0, cx1, cy0 + 4,
                    fill="#C49A3C", outline="",
                ))

            # 棋子图标（大号）
            icon_r = 26
            icon_cx = (cx0 + cx1) // 2
            icon_cy = cy0 + 44

            # 棋子阴影
            ids.append(c.create_oval(
                icon_cx - icon_r + 1, icon_cy - icon_r + 2,
                icon_cx + icon_r + 1, icon_cy + icon_r + 2,
                fill=COLOR_SHADOW, outline="",
            ))
            # 棋子主体
            ids.append(c.create_oval(
                icon_cx - icon_r, icon_cy - icon_r,
                icon_cx + icon_r, icon_cy + icon_r,
                fill=piece_color, outline=piece_ol, width=1,
            ))
            # 棋子高光
            ho = icon_r // 3
            ids.append(c.create_oval(
                icon_cx - ho - 2, icon_cy - ho - 2,
                icon_cx - ho + 2, icon_cy - ho + 2,
                fill="#FFFFFF", outline="",
            ))

            # 模式标题
            ids.append(c.create_text(
                icon_cx, cy0 + 95,
                text=title,
                fill="#FFE0B2" if is_hover else "#D4AE5E",
                font=("Microsoft YaHei", 15, "bold"),
                anchor="center",
            ))

            # 描述文字
            ids.append(c.create_text(
                icon_cx, cy0 + 138,
                text=desc,
                fill="#B8926A",
                font=("Microsoft YaHei", 10),
                anchor="center",
                justify="center",
            ))

        # 卡片元素也加 "color_sel" 标签
        for idx in (0, 1):
            for tid in self._color_card_ids[idx]:
                self.canvas.itemconfig(tid, tags=("color_sel",))

    def _hit_color_card(self, mx: int, my: int):
        """检测鼠标命中了哪个颜色选择卡片，返回索引或 None。"""
        for idx, (x0, y0, x1, y1) in enumerate(self._color_card_bounds):
            if x0 <= mx <= x1 and y0 <= my <= y1:
                return idx
        return None

    def _on_color_motion(self, event):
        """颜色选择界面鼠标移动，处理卡片 hover（只重绘卡片）。"""
        hit = self._hit_color_card(event.x, event.y)
        if hit != self._color_hover:
            self._color_hover = hit
            self._draw_color_select_cards(self.canvas, BOARD_AREA_W)
            # 更新 _color_sel_ids 供后续动画使用
            self._color_sel_ids = (
                list(self._color_bg_ids) +
                list(self._color_card_ids[0]) +
                list(self._color_card_ids[1])
            )

    def _handle_color_click(self, event):
        """处理颜色选择界面的点击。"""
        hit = self._hit_color_card(event.x, event.y)
        if hit is not None:
            player_color = hit + 1          # 0→1(黑), 1→2(白)
            self._pending_player_color = player_color
            if self._pending_ai_mode:
                self._show_difficulty_select()
            else:
                self._animate_to_game(False, player_color)

    # ==================== 难度选择界面（仅人机模式） ====================

    def _draw_difficulty_select(self):
        """绘制 AI 难度选择界面（低/中/高）。"""
        c = self.canvas
        W, H = WINDOW_WIDTH, WINDOW_HEIGHT
        BAW = BOARD_AREA_W

        self._diff_bg_ids = []
        self._diff_card_ids = [[], [], []]
        self._diff_hover = None

        self._draw_difficulty_select_bg(c, W, H, BAW)
        self._draw_difficulty_select_cards(c, BAW)

        self._diff_sel_ids = (
            list(self._diff_bg_ids) +
            list(self._diff_card_ids[0]) +
            list(self._diff_card_ids[1]) +
            list(self._diff_card_ids[2])
        )

        for tid in self._diff_sel_ids:
            self.canvas.itemconfig(tid, tags=("diff_sel",))

    def _draw_difficulty_select_bg(self, c, W: int, H: int, BAW: int):
        """难度选择界面背景。"""
        ids = self._diff_bg_ids

        ids.append(c.create_rectangle(0, 0, W, H, fill="#2C1810", outline=""))

        for i in range(24):
            alpha = 10 + i % 4
            ids.append(c.create_rectangle(
                0, i * (H // 24), BAW, (i + 1) * (H // 24),
                fill=f"#{alpha:02x}{alpha-2:02x}{alpha-4:02x}",
                outline="",
            ))

        gs = 40
        for r in range(0, H + gs, gs):
            for col in range(0, BAW + gs, gs):
                if (r // gs + col // gs) % 2 == 0:
                    ids.append(c.create_rectangle(
                        col, r, col + gs, r + gs,
                        fill="#3C2012", outline="", stipple="gray50",
                    ))

        # 标题
        ids.append(c.create_text(
            BAW // 2, 62, text="⚔ 选择 AI 难度",
            fill="#E8C97A",
            font=("Microsoft YaHei", 34, "bold"),
            anchor="center",
        ))

        ids.append(c.create_line(
            BAW // 2 - 90, 94, BAW // 2 + 90, 94,
            fill="#C49A3C", width=2,
        ))

        ids.append(c.create_text(
            BAW // 2, 124, text="选择合适的挑战难度",
            fill="#B8926A",
            font=("Microsoft YaHei", 13),
            anchor="center",
        ))

        ids.append(c.create_text(
            BAW // 2, H - 34,
            text="点击卡片选择难度",
            fill="#5C3D1E",
            font=("Microsoft YaHei", 11),
            anchor="center",
        ))

        self._draw_menu_right_side(c, ids)

    def _draw_difficulty_select_cards(self, c, BAW: int):
        """绘制/重绘三张难度选择卡片（hover 时只调用此方法）。"""
        for idx in (0, 1, 2):
            for tid in self._diff_card_ids[idx]:
                try:
                    self.canvas.delete(tid)
                except tk.TclError:
                    pass
            self._diff_card_ids[idx].clear()

        card_w, card_h = 150, 200
        card_y = 155
        gap = 18
        total_w = card_w * 3 + gap * 2
        left_x = (BAW - total_w) // 2

        self._diff_card_bounds = []

        difficulties = [
            ("♟ 入门",    "初级 AI\n适合新手练手\n",         "#4CAF50", "低"),
            ("♘ 进阶",    "中级 AI\n具备一定攻防能力\n",     "#FF9800", "中"),
            ("♛ 大师",    "高级 AI\n全方位评估局势\n",       "#E63946", "高"),
        ]

        for idx, (title, desc, accent_color, _) in enumerate(difficulties):
            cx0 = left_x + idx * (card_w + gap)
            cy0 = card_y
            cx1 = cx0 + card_w
            cy1 = cy0 + card_h
            self._diff_card_bounds.append((cx0, cy0, cx1, cy1))

            is_hover = (self._diff_hover == idx)
            card_fill = "#5C3A1C" if is_hover else "#3C2A1A"
            card_outline = accent_color if is_hover else "#5C3D1E"
            card_ow = 2 if is_hover else 1

            ids = self._diff_card_ids[idx]

            so = 4
            ids.append(c.create_rectangle(
                cx0 + so, cy0 + so, cx1 + so, cy1 + so,
                fill="#1A0E08", outline="",
            ))

            ids.append(c.create_rectangle(
                cx0, cy0, cx1, cy1,
                fill=card_fill, outline=card_outline, width=card_ow,
            ))

            if is_hover:
                ids.append(c.create_rectangle(
                    cx0, cy0, cx1, cy0 + 4,
                    fill=accent_color, outline="",
                ))

            # 难度图标（用 emoji 表示）
            icon_cx = (cx0 + cx1) // 2
            icon_cy = cy0 + 38
            ids.append(c.create_text(
                icon_cx, icon_cy,
                text=title[:1],  # emoji character
                fill=accent_color,
                font=("Microsoft YaHei", 36),
                anchor="center",
            ))

            # 标题
            ids.append(c.create_text(
                icon_cx, cy0 + 80,
                text=title[2:],
                fill="#FFE0B2" if is_hover else "#D4AE5E",
                font=("Microsoft YaHei", 17, "bold"),
                anchor="center",
            ))

            # 描述
            ids.append(c.create_text(
                icon_cx, cy0 + 148,
                text=desc,
                fill="#B8926A",
                font=("Microsoft YaHei", 10),
                anchor="center",
                justify="center",
            ))

        for idx in (0, 1, 2):
            for tid in self._diff_card_ids[idx]:
                self.canvas.itemconfig(tid, tags=("diff_sel",))

    def _hit_difficulty_card(self, mx: int, my: int):
        """检测鼠标命中了哪个难度卡片，返回索引或 None。"""
        for idx, (x0, y0, x1, y1) in enumerate(self._diff_card_bounds):
            if x0 <= mx <= x1 and y0 <= my <= y1:
                return idx
        return None

    def _on_difficulty_motion(self, event):
        """难度选择界面鼠标移动，处理卡片 hover（只重绘卡片）。"""
        hit = self._hit_difficulty_card(event.x, event.y)
        if hit != self._diff_hover:
            self._diff_hover = hit
            self._draw_difficulty_select_cards(self.canvas, BOARD_AREA_W)
            self._diff_sel_ids = (
                list(self._diff_bg_ids) +
                list(self._diff_card_ids[0]) +
                list(self._diff_card_ids[1]) +
                list(self._diff_card_ids[2])
            )

    def _handle_difficulty_click(self, event):
        """处理难度选择界面的点击。"""
        hit = self._hit_difficulty_card(event.x, event.y)
        if hit is not None:
            self.ai_difficulty = hit + 1          # 0→低, 1→中, 2→高
            self._animate_to_game(True, self._pending_player_color)

    def _on_menu_motion(self, event):
        """菜单界面鼠标移动，处理卡片 hover（只重绘卡片，不重建背景）。"""
        hit = self._hit_menu_card(event.x, event.y)
        if hit != self._menu_hover:
            self._menu_hover = hit
            self._draw_menu_cards(self.canvas, BOARD_AREA_W)
            # 更新 _menu_items 供后续动画使用
            self._menu_items = (
                list(self._menu_bg_ids) +
                list(self._menu_card_ids[0]) +
                list(self._menu_card_ids[1])
            )

    def _handle_menu_click(self, event):
        """处理菜单界面的点击 → 进入颜色选择界面。"""
        hit = self._hit_menu_card(event.x, event.y)
        if hit is not None:
            ai_mode = (hit == 1)  # 0=双人, 1=人机
            self._pending_ai_mode = ai_mode
            self._show_color_select()

    # ==================== 动画过渡 ====================

    _ANIM_FRAMES = 10          # 动画总帧数
    _ANIM_INTERVAL = 20        # 帧间隔 (ms)

    def _cancel_anim(self):
        """取消正在进行的动画。"""
        if self._anim_after_id:
            self.canvas.after_cancel(self._anim_after_id)
            self._anim_after_id = None

    def _show_color_select(self):
        """清空旧菜单元素，绘制颜色选择界面，进入 color_select 阶段。"""
        self.canvas.delete("menu")
        self._menu_items.clear()
        self._menu_bg_ids = []
        self._menu_card_ids = [[], []]
        self._menu_hover = None
        self._menu_card_bounds = []

        self._phase = "color_select"
        self._draw_color_select()

    def _show_difficulty_select(self):
        """清空颜色选择元素，绘制难度选择界面，进入 difficulty_select 阶段。"""
        self.canvas.delete("color_sel")
        self._color_sel_ids.clear()
        self._color_bg_ids = []
        self._color_card_ids = [[], []]
        self._color_hover = None
        self._color_card_bounds = []

        self._phase = "difficulty_select"
        self._draw_difficulty_select()

    def _animate_to_game(self, ai_mode: bool, player_color: int = 1):
        """从颜色/难度选择界面滑出 → 进入游戏（使用 tag 批量移动）。"""
        self._cancel_anim()
        self._anim_frame = 0
        self._phase = "anim_to_game"
        self.ai_mode = ai_mode
        self.player_color = player_color
        self._anim_target_ai = ai_mode
        self._anim_step_dy = -(WINDOW_HEIGHT + 50) // self._ANIM_FRAMES
        # 把当前界面的元素统一标上 anim_out 标签，方便批量移动
        for tid in self.canvas.find_all():
            tags = self.canvas.gettags(tid)
            if "color_sel" in tags or "diff_sel" in tags:
                self.canvas.addtag_withtag("anim_out", tid)
        self._do_anim_to_game_step()

    def _do_anim_to_game_step(self):
        """选择界面滑出：tag 批量上移。"""
        self._anim_frame += 1
        self.canvas.move("anim_out", 0, self._anim_step_dy)

        if self._anim_frame < self._ANIM_FRAMES:
            self._anim_after_id = self.canvas.after(
                self._ANIM_INTERVAL, self._do_anim_to_game_step,
            )
        else:
            self._anim_after_id = None
            self._finish_to_game()

    def _finish_to_game(self):
        """选择动画结束，切换到游戏界面。"""
        self._phase = "game"
        self._menu_hover = None
        self._menu_card_ids = [[], []]
        self._menu_items.clear()
        self._color_hover = None
        self._color_card_ids = [[], []]
        self._color_sel_ids.clear()
        self._diff_hover = None
        self._diff_card_ids = [[], [], []]
        self._diff_sel_ids.clear()
        self.game.reset()
        self.hover_pos = None
        if self._ai_after_id:
            self.canvas.after_cancel(self._ai_after_id)
            self._ai_after_id = None
        
        # 启动计时器
        self._start_timer()
        
        self.draw_all()
        self.panel_frame.place(x=PANEL_X + 5, y=10)
        self.panel_frame.lift()

        # 人机模式且玩家选白：AI 黑棋先行
        if self.ai_mode and self.player_color == 2:
            self._trigger_ai()

    def _start_timer(self):
        """开始计时器循环"""
        if self._timer_after_id:
            self.canvas.after_cancel(self._timer_after_id)
        self.game.time_start = self.game.get_current_time()
        self._update_timer()
    
    def _stop_timer(self):
        """停止计时器"""
        if self._timer_after_id:
            self.canvas.after_cancel(self._timer_after_id)
            self._timer_after_id = None
    
    def _update_timer(self):
        """更新计时器并检查超时"""
        if self._phase != "game" or self.game.game_over:
            self._stop_timer()
            return
        
        # 检查超时
        if self.game.check_timeout():
            # 超时判负
            self._show_toast(f"{'黑方' if self.game.timed_out_player == 1 else '白方'}超时，对方获胜！")
            self._update_panel()
            self.draw_all()
            self._stop_timer()
            return
        
        # 更新显示
        self._update_timer_display()
        
        # 每秒更新一次
        self._timer_after_id = self.canvas.after(1000, self._update_timer)

    def _animate_to_menu(self):
        """从游戏中返回到菜单。"""
        self._cancel_anim()
        self._anim_frame = 0
        self._phase = "anim_to_menu"

        self.canvas.delete("all")
        self._menu_items.clear()
        self._menu_bg_ids = []
        self._menu_card_ids = [[], []]
        self._menu_hover = None

        # 在负 Y 处绘制菜单
        offset_y = -(WINDOW_HEIGHT + 20)
        self._draw_menu_at_offset(offset_y)

        self._anim_step_dy = (WINDOW_HEIGHT + 30) // self._ANIM_FRAMES
        self._do_anim_to_menu_step()

    def _draw_menu_at_offset(self, offset_y: int):
        """在指定 Y 偏移位置绘制菜单（用于入场动画）。"""
        self._draw_menu()
        self.canvas.move("menu", 0, offset_y)

    def _do_anim_to_menu_step(self):
        """菜单滑入：tag 批量下移。"""
        self._anim_frame += 1
        self.canvas.move("menu", 0, self._anim_step_dy)

        if self._anim_frame < self._ANIM_FRAMES:
            self._anim_after_id = self.canvas.after(
                self._ANIM_INTERVAL, self._do_anim_to_menu_step,
            )
        else:
            self._anim_after_id = None
            self._finish_to_menu()

    def _finish_to_menu(self):
        """返回菜单动画结束（菜单已由动画定位到位，无需重绘）。"""
        self._phase = "menu"
        self._menu_hover = None
        self.player_color = 1
        self.ai_difficulty = 2
        self._pending_ai_mode = False
        self._victory_btn_bounds = None
        self._victory_btn_hover = False
        self.game.reset()
        self.hover_pos = None
        if self._ai_after_id:
            self.canvas.after_cancel(self._ai_after_id)
            self._ai_after_id = None
        # 停止计时器
        self._stop_timer()
        self.panel_frame.place_forget()

    # ==================== 返回菜单小按钮 ====================

    def _draw_return_btn(self):
        """在棋盘区域左上角绘制「返回菜单」小按钮。"""
        btn_x, btn_y = 8, 8
        btn_w, btn_h = 80, 24

        c = self.canvas
        # 按钮主体
        c.create_rectangle(
            btn_x, btn_y, btn_x + btn_w, btn_y + btn_h,
            fill="#3C2A1A", outline="#8B6914", width=1,
        )
        c.create_text(
            btn_x + btn_w // 2, btn_y + btn_h // 2,
            text="◄ 返回",
            fill="#D4AE5E",
            font=("Microsoft YaHei", 9),
            anchor="center",
        )
        # 存储返回按钮区域
        self._return_btn_rect = (btn_x, btn_y, btn_x + btn_w, btn_y + btn_h)

    def _hit_return_btn(self, mx: int, my: int):
        """检测鼠标是否点击了返回菜单按钮。"""
        if not hasattr(self, '_return_btn_rect'):
            return False
        x0, y0, x1, y1 = self._return_btn_rect
        return x0 <= mx <= x1 and y0 <= my <= y1

    # ==================== 坐标转换 ====================

    def pixel_to_board(self, px: int, py: int):
        """鼠标像素坐标 → 棋盘 (row, col)，失败返回 None。"""
        # 网格左上角 = 棋盘面左上角 + 内部留白
        grid_ox = BOARD_X + FRAME_TOTAL + BOARD_MARGIN
        grid_oy = BOARD_Y + FRAME_TOTAL + BOARD_MARGIN

        col = round((px - grid_ox) / CELL_SIZE)
        row = round((py - grid_oy) / CELL_SIZE)

        if 0 <= row < BOARD_SIZE and 0 <= col < BOARD_SIZE:
            cx = grid_ox + col * CELL_SIZE
            cy = grid_oy + row * CELL_SIZE
            dist = ((px - cx) ** 2 + (py - cy) ** 2) ** 0.5
            if dist < CELL_SIZE // 2:
                return row, col
        return None

    def board_to_pixel(self, row: int, col: int):
        """棋盘坐标 → 画布像素中心点。"""
        cx = BOARD_X + FRAME_TOTAL + BOARD_MARGIN + col * CELL_SIZE
        cy = BOARD_Y + FRAME_TOTAL + BOARD_MARGIN + row * CELL_SIZE
        return cx, cy

    # ==================== 事件处理 ====================

    def on_click(self, event):
        # ---- 菜单阶段 ----
        if self._phase == "menu":
            self._handle_menu_click(event)
            return
        # ---- 颜色选择阶段 ----
        if self._phase == "color_select":
            self._handle_color_click(event)
            return
        # ---- 难度选择阶段 ----
        if self._phase == "difficulty_select":
            self._handle_difficulty_click(event)
            return
        # ---- 动画中 ----
        if self._phase.startswith("anim"):
            return
        # ---- 游戏阶段：返回菜单按钮 ----
        if self._hit_return_btn(event.x, event.y):
            self._animate_to_menu()
            return

        # ---- 游戏阶段：胜利按钮"挑战下一难度" ----
        if self._hit_victory_btn(event.x, event.y):
            self._click_victory_btn()
            return

        pos = self.pixel_to_board(event.x, event.y)
        if pos is None or self.game.game_over:
            return

        # 人机模式：非玩家回合拒绝点击
        if self.ai_mode and self.game.current_player != self.player_color:
            return

        row, col = pos
        if self.game.place_piece(row, col):
            self.draw_all()
            # 人机模式：落子后触发 AI
            if self.ai_mode and not self.game.game_over:
                self._trigger_ai()

    def on_mouse_move(self, event):
        # ---- 菜单阶段 ----
        if self._phase == "menu":
            self._on_menu_motion(event)
            return
        # ---- 颜色选择阶段 ----
        if self._phase == "color_select":
            self._on_color_motion(event)
            return
        # ---- 难度选择阶段 ----
        if self._phase == "difficulty_select":
            self._on_difficulty_motion(event)
            return
        # ---- 动画中 ----
        if self._phase.startswith("anim"):
            return

        if self.game.game_over:
            # 处理胜利按钮 hover
            if self._victory_btn_bounds is not None:
                was_hover = self._victory_btn_hover
                self._victory_btn_hover = self._hit_victory_btn(event.x, event.y)
                if self._victory_btn_hover != was_hover:
                    self.draw_all()
                return
            return
        pos = self.pixel_to_board(event.x, event.y)
        if pos != self.hover_pos:
            self.hover_pos = pos
            self.draw_all()

    def reset_game(self):
        if self._phase != "game":
            return
        self.game.reset()
        self.hover_pos = None
        self._victory_btn_bounds = None
        self._victory_btn_hover = False
        # 取消待执行的 AI 落子
        if self._ai_after_id:
            self.canvas.after_cancel(self._ai_after_id)
            self._ai_after_id = None
        # 重启计时器
        self._start_timer()
        self.draw_all()
        self._update_panel()

        # 人机模式且玩家选白：AI 黑棋先行
        if self.ai_mode and self.player_color == 2:
            self._trigger_ai()

    def undo_move(self):
        if self._phase != "game":
            return
        # 人机模式下取消待执行的 AI 落子
        if self._ai_after_id:
            self.canvas.after_cancel(self._ai_after_id)
            self._ai_after_id = None

        if self.ai_mode and not self.game.game_over:
            # 人机模式回退两步（AI + 玩家），但只消耗一次悔棋机会
            undone = 0
            # 先尝试悔棋（检查次数）
            if self.game.move_history:
                # 检查当前玩家是否还有悔棋次数
                if self.game.current_player == 1:  # 黑方要悔棋
                    if self.game.black_undo_count >= self.game.undo_limit:
                        self._show_toast("悔棋次数已用完")
                        return
                else:  # 白方要悔棋
                    if self.game.white_undo_count >= self.game.undo_limit:
                        self._show_toast("悔棋次数已用完")
                        return
                
                # 有悔棋次数，尝试悔棋
                while undone < 2 and self.game.move_history:
                    if self.game.undo():
                        undone += 1
                    else:
                        break
                if undone > 0:
                    self.hover_pos = None
                    self.draw_all()
                    self._update_panel()
                    # 撤销后若轮到 AI，触发 AI 落子
                    if (not self.game.game_over
                            and self.game.current_player != self.player_color):
                        self._trigger_ai()
                else:
                    self._show_toast("没有棋子可以悔棋")
            else:
                self._show_toast("没有棋子可以悔棋")
        else:
            # 双人模式或游戏结束
            if self.game.undo():
                self.hover_pos = None
                self.draw_all()
                self._update_panel()
            else:
                # 检查是否是悔棋次数用完导致的失败
                if self.game.move_history:
                    if self.game.current_player == 1 and self.game.black_undo_count >= self.game.undo_limit:
                        self._show_toast("黑方悔棋次数已用完")
                    elif self.game.current_player == 2 and self.game.white_undo_count >= self.game.undo_limit:
                        self._show_toast("白方悔棋次数已用完")
                    else:
                        self._show_toast("没有棋子可以悔棋")

    # ==================== Toast 提示 ====================

    def _show_toast(self, text: str, duration_ms: int = 1500):
        """在棋盘区域上方显示短暂提示文字，自动消失。"""
        self._toast_text = text
        self._draw_toast()

        # 取消旧的定时器
        if hasattr(self, '_toast_after_id') and self._toast_after_id:
            self.canvas.after_cancel(self._toast_after_id)
        self._toast_after_id = self.canvas.after(duration_ms, self._hide_toast)

    def _draw_toast(self):
        """在画布上绘制 toast 提示文字。"""
        if not hasattr(self, '_toast_text') or not self._toast_text:
            return
        cx = WINDOW_WIDTH // 2
        cy = WINDOW_HEIGHT - 36

        # 背景条
        tw = len(self._toast_text) * 20 + 40
        th = 30
        self.canvas.create_rectangle(
            cx - tw // 2, cy - th // 2,
            cx + tw // 2, cy + th // 2,
            fill="#3C2A1A", outline="#C49A3C", width=1,
        )
        # 文字
        self.canvas.create_text(
            cx, cy,
            text=self._toast_text,
            fill="#FFE0B2",
            font=("Microsoft YaHei", 11),
            anchor="center",
        )

    def _hide_toast(self):
        """隐藏 toast 并重绘界面。"""
        self._toast_text = ""
        self._toast_after_id = None
        self.draw_all()

    # ==================== 人机对战 ====================

    def _trigger_ai(self):
        """延迟触发 AI 落子（300ms 后）。"""
        self._ai_after_id = self.canvas.after(300, self._ai_move)

    def _ai_move(self):
        """AI 落子：评分 → 添加难度噪声 → 选最优位置 → 下子。"""
        self._ai_after_id = None
        if self.game.game_over:
            return

        ai_color = 3 - self.player_color
        best_score = -1
        best_r, best_c = -1, -1

        for r in range(BOARD_SIZE):
            for c in range(BOARD_SIZE):
                if self.game.board[r][c] != 0:
                    continue
                # 综合评分 = 防守分（堵玩家）×1.1 + 进攻分（AI 自己）
                defend = self._eval_pos(r, c, self.player_color)
                attack = self._eval_pos(r, c, ai_color)
                score = int(defend * 1.1) + attack

                # 难度噪声：中低难度添加随机扰动
                diff = self.ai_difficulty
                if diff == 1:          # 低难度：大噪声
                    noise = random.randint(-score // 2, score // 2)
                elif diff == 2:        # 中难度：中等噪声
                    noise = random.randint(-score // 4, score // 4)
                else:                  # 高难度：无噪声
                    noise = 0
                score += noise

                if score > best_score:
                    best_score = score
                    best_r, best_c = r, c

        if best_r >= 0:
            self.game.place_piece(best_r, best_c)
            self.draw_all()

    def _eval_pos(self, row: int, col: int, player: int) -> int:
        """评估某空位对指定玩家的价值（四方向扫描）。"""
        dirs = [(0, 1), (1, 0), (1, 1), (1, -1)]
        total = 0
        b = self.game.board

        for dr, dc in dirs:
            cnt = 1           # 含当前空位
            open_ends = 0

            # 正方向连续子
            r, c = row + dr, col + dc
            while 0 <= r < BOARD_SIZE and 0 <= c < BOARD_SIZE and b[r][c] == player:
                cnt += 1; r += dr; c += dc
            if 0 <= r < BOARD_SIZE and 0 <= c < BOARD_SIZE and b[r][c] == 0:
                open_ends += 1

            # 反方向连续子
            r, c = row - dr, col - dc
            while 0 <= r < BOARD_SIZE and 0 <= c < BOARD_SIZE and b[r][c] == player:
                cnt += 1; r -= dr; c -= dc
            if 0 <= r < BOARD_SIZE and 0 <= c < BOARD_SIZE and b[r][c] == 0:
                open_ends += 1

            if open_ends == 0 and cnt < 5:
                continue

            # 评分映射
            if cnt >= 5:
                total += 100000
            elif cnt == 4:
                total += 10000 if open_ends == 2 else 3000
            elif cnt == 3:
                total += 1000 if open_ends == 2 else 300
            elif cnt == 2:
                total += 100 if open_ends == 2 else 30
            else:
                total += 10 if open_ends == 2 else 3

        return total

    # ==================== 面板更新 ====================

    def _update_panel(self):
        """更新右侧面板：模式文字 + 回合指示器 + 步数。"""
        g = self.game

        # ---------- 对战模式文字 ----------
        color_name = "执黑" if self.player_color == 1 else "执白"
        diff_names = {1: "低", 2: "中", 3: "高"}
        if self.ai_mode:
            diff_name = diff_names.get(self.ai_difficulty, "中")
            mode_text = f"人机对战 · {diff_name}难度"
            mode_color = "#C0392B"
        else:
            mode_text = f"双人对战 · 你{color_name}"
            mode_color = "#6B8E23"
        self.mode_dot.config(fg=mode_color)
        self.mode_label.config(text=mode_text, fg=mode_color)

        # ---------- 回合指示器圆点 ----------
        self.turn_indicator.delete("all")
        if g.game_over:
            pass
        else:
            dot_color = "#2D2D2D" if g.current_player == 1 else "#F5F5F5"
            dot_outline = "#555555" if g.current_player == 1 else "#BBBBBB"
            self.turn_indicator.create_oval(
                1, 1, 17, 17,
                fill=dot_color, outline=dot_outline, width=1,
            )

        # ---------- 回合文字 ----------
        if g.game_over:
            if g.winner == self.player_color:
                winner_name = "你赢了！" if self.ai_mode else (
                    "黑棋获胜！" if g.winner == 1 else "白棋获胜！")
                txt = winner_name
                clr = "#E63946"
            elif g.winner != 0:
                loser_name = "AI 赢了" if self.ai_mode else (
                    "黑棋获胜！" if g.winner == 1 else "白棋获胜！")
                txt = loser_name
                clr = "#E63946"
            else:
                txt = "平局"
                clr = COLOR_TEXT_LIGHT
            self.turn_label.config(text=txt, fg=clr)
        else:
            if self.ai_mode:
                txt = "你的回合" if g.current_player == self.player_color else "AI 思考中..."
            else:
                txt = "黑棋回合" if g.current_player == 1 else "白棋回合"
            self.turn_label.config(text=txt, fg=COLOR_TEXT)

        # ---------- 计时器更新 ----------
        self._update_timer_display()

        # ---------- 步数 ----------
        self.move_count_label.config(
            text=f"步数: {len(g.move_history)}",
        )

        # ---------- 悔棋次数 ----------
        black_remaining = g.undo_limit - g.black_undo_count
        white_remaining = g.undo_limit - g.white_undo_count
        self.undo_count_label.config(
            text=f"悔棋: 黑方{black_remaining}次 白方{white_remaining}次",
        )

    def _update_timer_display(self):
        """更新计时器显示"""
        g = self.game
        
        # 格式化时间为 MM:SS
        def format_time(seconds: int) -> str:
            if seconds < 0:
                seconds = 0
            mins = seconds // 60
            secs = seconds % 60
            return f"{mins:02d}:{secs:02d}"
        
        # 更新当前回合计时器显示
        if not g.game_over:
            current_time = g.get_current_player_time()
            player_name = "黑方" if g.current_player == 1 else "白方"
            self.current_timer_label.config(
                text=f"{player_name}回合: {format_time(current_time)}",
                fg="#E63946" if current_time <= 30 else "#2E7D32"  # 少于30秒变红色
            )
            # 更新黑方和白方标签显示当前状态
            self.black_time_label.config(
                text="黑方: 回合中" if g.current_player == 1 else "黑方: 等待中",
                fg="#E63946" if g.current_player == 1 and current_time <= 30 else COLOR_TEXT
            )
            self.white_time_label.config(
                text="白方: 回合中" if g.current_player == 2 else "白方: 等待中",
                fg="#E63946" if g.current_player == 2 and current_time <= 30 else COLOR_TEXT
            )
        else:
            self.current_timer_label.config(text="对局结束")
            self.black_time_label.config(text="黑方: 结束")
            self.white_time_label.config(text="白方: 结束")

    # ==================== 主绘制 ====================

    def draw_all(self):
        """清空画布并重新绘制全部内容（菜单 / 颜色选择 / 游戏界面）。"""
        self.canvas.delete("all")
        self._menu_items.clear()

        if self._phase == "menu":
            self._draw_menu()
            return

        if self._phase == "color_select":
            self._draw_color_select()
            return

        if self._phase == "difficulty_select":
            self._draw_difficulty_select()
            return

        # ---- 游戏界面 ----
        self._draw_bg_panel()          # 右侧面板背景色块
        self._draw_board_frame()       # 木质多层边框
        self._draw_board_face()        # 棋盘面 + 网格线 + 星位
        self._draw_coord_labels()      # 坐标标注
        self._draw_win_line()          # 获胜五连高亮线（在棋子下方）
        self._draw_pieces()            # 所有棋子
        self._draw_hover_hint()        # 悬浮预览
        self._draw_victory_banner()    # 顶部胜利横幅
        self._draw_toast()             # 底部提示文字
        self._draw_return_btn()        # 返回菜单小按钮
        self._update_panel()           # 更新右侧文字

    # ==================== 棋盘绘制（核心） ====================

    def _draw_bg_panel(self):
        """在画布上填充右侧面板底色区域。"""
        self.canvas.create_rectangle(
            PANEL_X, 2, WINDOW_WIDTH - 2, WINDOW_HEIGHT - 2,
            fill=COLOR_PANEL_BG, outline="",
        )

    def _draw_board_frame(self):
        """
        绘制棋盘外围木质边框。
        由外到内共四层，营造立体木框效果。
        """
        fx, fy = BOARD_X, BOARD_Y            # 边框左上角
        fs = BOARD_TOTAL                      # 边框总尺寸: 532
        fo = FRAME_OUTER                     # 外框厚度: 16

        # ---- 第一层：深色外框阴影（最外层） ----
        self.canvas.create_rectangle(
            fx, fy, fx + fs, fy + fs,
            fill=COLOR_FRAME_DARK, outline="", width=0,
        )

        # ---- 第二层：中木色框 ----
        self.canvas.create_rectangle(
            fx + 2, fy + 2,
            fx + fs - 2, fy + fs - 2,
            fill=COLOR_FRAME_MID, outline="", width=0,
        )

        # ---- 第三层：浅木色主体框 ----
        self.canvas.create_rectangle(
            fx + 6, fy + 6,
            fx + fs - 6, fy + fs - 6,
            fill=COLOR_FRAME_LIGHT, outline="", width=0,
        )

        # ---- 第四层：高光线，模拟立体边缘 ----
        # 上边高光
        self.canvas.create_line(
            fx + fo, fy + fo,
            fx + fs - fo, fy + fo,
            fill=COLOR_FRAME_HILITE, width=2,
        )
        # 左边高光
        self.canvas.create_line(
            fx + fo, fy + fo,
            fx + fo, fy + fs - fo,
            fill=COLOR_FRAME_HILITE, width=2,
        )
        # 下边阴影线
        self.canvas.create_line(
            fx + fo, fy + fs - fo,
            fx + fs - fo, fy + fs - fo,
            fill=COLOR_FRAME_DARK, width=2,
        )
        # 右边阴影线
        self.canvas.create_line(
            fx + fs - fo, fy + fo,
            fx + fs - fo, fy + fs - fo,
            fill=COLOR_FRAME_DARK, width=2,
        )

        # ---- 棋盘面（网格背景） ----
        bfx = BOARD_X + FRAME_TOTAL      # 棋盘面左上角 X
        bfy = BOARD_Y + FRAME_TOTAL      # 棋盘面左上角 Y
        self.canvas.create_rectangle(
            bfx, bfy,
            bfx + BOARD_FACE, bfy + BOARD_FACE,
            fill=COLOR_BOARD_FACE, outline="",
        )

    def _draw_board_face(self):
        """在棋盘面上绘制网格线和星位标记。"""
        grid_ox = BOARD_X + FRAME_TOTAL + BOARD_MARGIN
        grid_oy = BOARD_Y + FRAME_TOTAL + BOARD_MARGIN
        line_end_x = grid_ox + GRID_PIXEL
        line_end_y = grid_oy + GRID_PIXEL

        # ---- 网格线 ----
        for i in range(BOARD_SIZE):
            # 水平线
            y = grid_oy + i * CELL_SIZE
            self.canvas.create_line(
                grid_ox, y, line_end_x, y,
                fill=COLOR_GRID_LINE, width=1,
            )
            # 垂直线
            x = grid_ox + i * CELL_SIZE
            self.canvas.create_line(
                x, grid_oy, x, line_end_y,
                fill=COLOR_GRID_LINE, width=1,
            )

        # ---- 星位标记（天元 + 四隅星，9个点） ----
        star_points = [
            (3, 3), (3, 7), (3, 11),
            (7, 3), (7, 7), (7, 11),
            (11, 3), (11, 7), (11, 11),
        ]
        sr = 4  # 星位圆点半径
        for row, col in star_points:
            cx, cy = self.board_to_pixel(row, col)
            self.canvas.create_oval(
                cx - sr, cy - sr, cx + sr, cy + sr,
                fill=COLOR_GRID_LINE, outline="",
            )

    def _draw_coord_labels(self):
        """
        绘制棋盘坐标标注（列号 A-O 在上方/下方，行号 1-15 在左侧/右侧）。
        """
        font = ("Microsoft YaHei", 8)
        grid_ox = BOARD_X + FRAME_TOTAL + BOARD_MARGIN
        grid_oy = BOARD_Y + FRAME_TOTAL + BOARD_MARGIN

        # 列标 A-O（字母）
        col_labels = [chr(ord('A') + i) for i in range(BOARD_SIZE)]
        for i, label in enumerate(col_labels):
            cx = grid_ox + i * CELL_SIZE
            # 上方
            self.canvas.create_text(
                cx, BOARD_Y + FRAME_TOTAL + 8,
                text=label, fill=COLOR_FRAME_DARK, font=font, anchor="center",
            )
            # 下方
            self.canvas.create_text(
                cx, BOARD_Y + BOARD_TOTAL - FRAME_TOTAL - 8,
                text=label, fill=COLOR_FRAME_DARK, font=font, anchor="center",
            )

        # 行标 1-15（数字）
        for i in range(BOARD_SIZE):
            cy = grid_oy + i * CELL_SIZE
            # 左侧
            self.canvas.create_text(
                BOARD_X + FRAME_TOTAL + 8, cy,
                text=str(i + 1), fill=COLOR_FRAME_DARK, font=font, anchor="center",
            )
            # 右侧
            self.canvas.create_text(
                BOARD_X + BOARD_TOTAL - FRAME_TOTAL - 8, cy,
                text=str(i + 1), fill=COLOR_FRAME_DARK, font=font, anchor="center",
            )

    # ==================== 棋子绘制 ====================

    def _draw_pieces(self):
        """绘制棋盘上所有棋子。"""
        for row in range(BOARD_SIZE):
            for col in range(BOARD_SIZE):
                piece = self.game.board[row][col]
                if piece != 0:
                    self._draw_one_piece(row, col, piece)

        # 高亮上一步落子位置
        if self.game.last_move and not self.game.game_over:
            r, c = self.game.last_move
            cx, cy = self.board_to_pixel(r, c)
            self.canvas.create_oval(
                cx - 4, cy - 4, cx + 4, cy + 4,
                outline=COLOR_HIGHLIGHT, width=2,
            )

    def _draw_one_piece(self, row: int, col: int, player: int):
        """绘制单枚棋子，包含阴影、主体、高光三层。"""
        cx, cy = self.board_to_pixel(row, col)
        r = PIECE_RADIUS

        color = COLOR_BLACK if player == 1 else COLOR_WHITE
        outline = "#555555" if player == 1 else "#BBBBBB"

        # 阴影（右下偏移）
        self.canvas.create_oval(
            cx - r + 1, cy - r + 2, cx + r + 1, cy + r + 2,
            fill=COLOR_SHADOW, outline="",
        )
        # 棋子主体
        self.canvas.create_oval(
            cx - r, cy - r, cx + r, cy + r,
            fill=color, outline=outline, width=1,
        )
        # 高光反光（左上小圆）
        ho = r // 3
        self.canvas.create_oval(
            cx - ho - 2, cy - ho - 2, cx - ho + 2, cy - ho + 2,
            fill="#FFFFFF", outline="",
        )

    def _draw_hover_hint(self):
        """鼠标悬浮于空交叉点时显示预览圆点（人机模式下 AI 回合不显示）。"""
        if self.hover_pos is None or self.game.game_over:
            return
        # 人机模式中，AI 回合不显示悬浮预览
        if self.ai_mode and self.game.current_player != self.player_color:
            return
        row, col = self.hover_pos
        if self.game.board[row][col] != 0:
            return

        cx, cy = self.board_to_pixel(row, col)
        preview_r = 5
        color = COLOR_BLACK if self.game.current_player == 1 else COLOR_WHITE
        self.canvas.create_oval(
            cx - preview_r, cy - preview_r, cx + preview_r, cy + preview_r,
            fill=color, outline="#999999", width=1,
        )

    # ==================== 胜利横幅 ====================

    def _draw_win_line(self):
        """在获胜的五连子上绘制高亮标记线段。"""
        if not self.game.game_over or self.game.winner == 0:
            return
        wl = self.game.win_line
        if wl is None:
            return

        r0, c0, r1, c1 = wl
        x0, y0 = self.board_to_pixel(r0, c0)
        x1, y1 = self.board_to_pixel(r1, c1)

        # 半透明底色宽线
        self.canvas.create_line(
            x0, y0, x1, y1,
            fill="#FF4444", width=8, stipple="gray25",
        )
        # 实色细边线
        self.canvas.create_line(
            x0, y0, x1, y1,
            fill=COLOR_HIGHLIGHT, width=3,
        )

    def _draw_victory_banner(self):
        """游戏结束时在窗口顶部绘制醒目大号胜利横幅。"""
        if not self.game.game_over:
            return

        winner = self.game.winner

        # ---------- 横幅配色 ----------
        if winner == self.player_color:            # 玩家获胜
            banner_fill = "#222222" if winner == 1 else "#FAFAFA"
            text_main = "你 赢 了 ！" if self.ai_mode else (
                "黑 棋 胜 利" if winner == 1 else "白 棋 胜 利")
            text_color  = "#FFD700" if winner == 1 else "#1A1A2E"
            accent      = "#FFD700" if winner == 1 else "#2D2D2D"
        elif winner != 0:                           # AI / 对方获胜
            banner_fill = "#FAFAFA" if winner == 1 else "#222222"
            text_main = "AI 获 胜" if self.ai_mode else (
                "黑 棋 胜 利" if winner == 1 else "白 棋 胜 利")
            text_color  = "#1A1A2E" if winner == 1 else "#FFD700"
            accent      = "#2D2D2D" if winner == 1 else "#FFD700"
        else:                    # 平局
            banner_fill = "#6D5C3F"
            text_main   = "平  局"
            text_color  = "#FFFFFF"
            accent      = "#FFE0B2"

        # ---------- 尺寸与位置 ----------
        bw, bh = 460, 56
        bx = (BOARD_AREA_W - bw) // 2
        by = 42

        # ---------- 半透明遮罩层 ----------
        self.canvas.create_rectangle(
            0, 0, WINDOW_WIDTH, WINDOW_HEIGHT,
            fill="#000000", outline="", stipple="gray12",
        )

        # ---------- 横幅阴影 ----------
        self.canvas.create_rectangle(
            bx + 4, by + 4, bx + bw + 4, by + bh + 4,
            fill="#000000", outline="", stipple="gray25",
        )
        # ---------- 横幅主体 ----------
        self.canvas.create_rectangle(
            bx, by, bx + bw, by + bh,
            fill=banner_fill, outline=accent, width=3,
        )

        # ---------- 上下装饰线 ----------
        self.canvas.create_line(
            bx + 20, by + 12, bx + bw - 20, by + 12,
            fill=accent, width=1,
        )
        self.canvas.create_line(
            bx + 20, by + bh - 12, bx + bw - 20, by + bh - 12,
            fill=accent, width=1,
        )

        # ---------- 胜利文字 ----------
        self.canvas.create_text(
            bx + bw // 2, by + bh // 2,
            text=text_main,
            fill=text_color,
            font=("Microsoft YaHei", 26, "bold"),
            anchor="center",
        )

        # ---------- 玩家图标 ----------
        if winner in (1, 2):
            icon_fill = COLOR_BLACK if winner == 1 else COLOR_WHITE
            icon_outline = "#555555" if winner == 1 else "#BBBBBB"
            # 左侧棋子图标
            self.canvas.create_oval(
                bx + 50, by + bh // 2 - 11,
                bx + 72, by + bh // 2 + 11,
                fill=icon_fill, outline=icon_outline, width=1,
            )
            self.canvas.create_oval(
                bx + 54, by + bh // 2 - 5,
                bx + 60, by + bh // 2 + 1,
                fill="#FFFFFF" if winner == 1 else "#4A4A4A", outline="",
            )
            # 右侧棋子图标
            self.canvas.create_oval(
                bx + bw - 72, by + bh // 2 - 11,
                bx + bw - 50, by + bh // 2 + 11,
                fill=icon_fill, outline=icon_outline, width=1,
            )
            self.canvas.create_oval(
                bx + bw - 60, by + bh // 2 - 5,
                bx + bw - 54, by + bh // 2 + 1,
                fill="#FFFFFF" if winner == 1 else "#4A4A4A", outline="",
            )

        # ---------- 底部操作提示 ----------
        prompt_y = by + bh + 24
        self.canvas.create_text(
            bx + bw // 2, prompt_y,
            text="按 R 重新开始  ·  按 ESC 退出",
            fill="#DDDDDD" if winner == 1 else COLOR_TEXT,
            font=("Microsoft YaHei", 10),
            anchor="center",
        )

        # ---------- "挑战下一难度" 按钮（仅人机 + 玩家获胜 + 非最高难度） ----------
        if self.ai_mode and winner == self.player_color and self.ai_difficulty < 3:
            self._draw_victory_challenge_btn(bx, bw, prompt_y)
        else:
            self._victory_btn_bounds = None
            self._victory_btn_hover = False

    # ==================== 胜利按钮 ====================

    def _draw_victory_challenge_btn(self, bx: int, bw: int, prompt_y: int):
        """在胜利横幅下方绘制"挑战下一难度"按钮。"""
        # 按钮尺寸
        btn_w, btn_h = 220, 40
        cx = bx + bw // 2
        cy = prompt_y + 28
        x0 = cx - btn_w // 2
        y0 = cy - btn_h // 2
        x1 = cx + btn_w // 2
        y1 = cy + btn_h // 2
        self._victory_btn_bounds = (x0, y0, x1, y1)

        hover = self._victory_btn_hover

        # 难度名称映射
        next_diff_names = {1: "进阶", 2: "大师"}
        next_diff = next_diff_names.get(self.ai_difficulty, "更高")

        if hover:
            btn_fill = "#E63946"
            btn_outline = "#FF6B6B"
            text_color = "#FFFFFF"
            shadow_offset = 2
        else:
            btn_fill = "#C0392B"
            btn_outline = "#E74C3C"
            text_color = "#FFE0B2"
            shadow_offset = 3

        # 阴影
        self.canvas.create_rectangle(
            x0 + shadow_offset, y0 + shadow_offset,
            x1 + shadow_offset, y1 + shadow_offset,
            fill="#000000", outline="", stipple="gray25",
        )
        # 主体
        self.canvas.create_rectangle(
            x0, y0, x1, y1,
            fill=btn_fill, outline=btn_outline, width=2,
        )
        # 左侧箭头装饰
        self.canvas.create_text(
            x0 + 22, cy,
            text="▶",
            fill=text_color,
            font=("Microsoft YaHei", 12, "bold"),
            anchor="center",
        )
        # 按钮文字
        self.canvas.create_text(
            cx, cy,
            text=f"挑 战 {next_diff} 难 度",
            fill=text_color,
            font=("Microsoft YaHei", 16, "bold"),
            anchor="center",
        )
        # 右侧箭头装饰
        self.canvas.create_text(
            x1 - 22, cy,
            text="◀",
            fill=text_color,
            font=("Microsoft YaHei", 12, "bold"),
            anchor="center",
        )

    def _hit_victory_btn(self, mx: int, my: int) -> bool:
        """检测鼠标是否命中了胜利按钮。"""
        if self._victory_btn_bounds is None:
            return False
        x0, y0, x1, y1 = self._victory_btn_bounds
        return x0 <= mx <= x1 and y0 <= my <= y1

    def _click_victory_btn(self):
        """点击挑战下一难度按钮：升高难度并重新开始游戏。"""
        if self.ai_difficulty < 3:
            self.ai_difficulty += 1
            self._victory_btn_bounds = None
            self._victory_btn_hover = False
            self.game.reset()
            self.hover_pos = None
            self.draw_all()
            self._update_panel()
            # 如果玩家选白子（AI 先手），触发 AI
            if self.ai_mode and self.player_color == 2:
                self._trigger_ai()

    # ==================== 启动 ====================

    def run(self):
        self.root.mainloop()


if __name__ == "__main__":
    GomokuApp().run()
