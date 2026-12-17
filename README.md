
import streamlit as st
import sqlite3
import uuid
import html
import hashlib
import math
from datetime import datetime

# -------------------------
# 기본 설정
# -------------------------
st.set_page_config(
    page_title="Memory Tree",
    page_icon="🎄",
    layout="wide"
)

DB_PATH = "memory_tree.db"
PAGE_SIZE = 20
MAX_ORNAMENTS = 120

CATEGORIES = ["일상", "칭찬", "정보", "질문", "자유"]

ORNAMENTS = {
    "빨간 공": "🔴",
    "파란 공": "🔵",
    "노란 별": "⭐",
    "초록 별": "🌟",
    "선물 상자": "🎁",
    "눈송이": "❄️"
}

# -------------------------
# 데이터베이스
# -------------------------
def get_connection():
    return sqlite3.connect(DB_PATH, check_same_thread=False)


def initialize_database():
    with get_connection() as conn:
        conn.execute("""
            CREATE TABLE IF NOT EXISTS memos (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                nickname TEXT NOT NULL,
                author_id TEXT NOT NULL,
                title TEXT NOT NULL,
                content TEXT NOT NULL,
                category TEXT NOT NULL,
                ornament TEXT NOT NULL,
                likes INTEGER DEFAULT 0,
                created_at TEXT NOT NULL
            )
        """)

        conn.execute("""
            CREATE INDEX IF NOT EXISTS idx_memos_created
            ON memos(created_at)
        """)

        conn.execute("""
            CREATE INDEX IF NOT EXISTS idx_memos_category
            ON memos(category)
        """)

        conn.commit()


def add_memo(nickname, author_id, title, content, category, ornament):
    with get_connection() as conn:
        conn.execute("""
            INSERT INTO memos
            (nickname, author_id, title, content, category, ornament, created_at)
            VALUES (?, ?, ?, ?, ?, ?, ?)
        """, (
            nickname,
            author_id,
            title,
            content,
            category,
            ornament,
            datetime.now().strftime("%Y-%m-%d %H:%M")
        ))
        conn.commit()


def get_memos(search, category, sort):
    conditions = []
    values = []

    if search:
        conditions.append("(title LIKE ? OR content LIKE ?)")
        keyword = f"%{search}%"
        values.extend([keyword, keyword])

    if category != "전체":
        conditions.append("category = ?")
        values.append(category)

    where_sql = ""
    if conditions:
        where_sql = "WHERE " + " AND ".join(conditions)

    order_sql = "created_at DESC, id DESC"
    if sort == "좋아요순":
        order_sql = "likes DESC, created_at DESC, id DESC"

    with get_connection() as conn:
        total = conn.execute(
            f"SELECT COUNT(*) FROM memos {where_sql}",
            values
        ).fetchone()[0]

        rows = conn.execute(
            f"""
            SELECT id, nickname, author_id, title, content,
                   category, ornament, likes, created_at
            FROM memos
            {where_sql}
            ORDER BY {order_sql}
            """,
            values
        ).fetchall()

    return rows, total


def delete_my_memo(memo_id, author_id):
    # 작성자 ID까지 확인하므로 다른 사람의 게시물은 삭제할 수 없음
    with get_connection() as conn:
        conn.execute(
            "DELETE FROM memos WHERE id = ? AND author_id = ?",
            (memo_id, author_id)
        )
        conn.commit()


def like_memo(memo_id):
    with get_connection() as conn:
        conn.execute(
            "UPDATE memos SET likes = likes + 1 WHERE id = ?",
            (memo_id,)
        )
        conn.commit()


initialize_database()

# -------------------------
# 세션 설정
# -------------------------
if "user_id" not in st.session_state:
    st.session_state.user_id = str(uuid.uuid4())

if "nickname" not in st.session_state:
    st.session_state.nickname = ""

if "page" not in st.session_state:
    st.session_state.page = 0

# -------------------------
# CSS 디자인
# -------------------------
st.markdown("""
<style>
.stApp {
    background: #101713;
    color: #f5f5f5;
}

h1, h2, h3 {
    color: #f5d77b !important;
}

p, label, span {
    color: #eeeeee;
}

div[data-testid="stForm"] {
    background: #19251e;
    border: 1px solid #354a39;
    border-radius: 15px;
    padding: 20px;
}

div[data-testid="stVerticalBlockBorderWrapper"] {
    background: #19251e;
    border-radius: 12px;
}

.stButton button {
    border-radius: 10px;
}

.tree-container {
    position: relative;
    width: 100%;
    max-width: 540px;
    height: 490px;
    margin: 20px auto;
    background: #142019;
    border: 1px solid #354a39;
    border-radius: 18px;
    overflow: hidden;
}

.tree-shape {
    position: absolute;
    left: 50%;
    top: 25px;
    transform: translateX(-50%);
    width: 390px;
    height: 400px;
    background: linear-gradient(150deg, #267b43, #124629 75%);
    clip-path: polygon(50% 0%, 100% 100%, 0% 100%);
}

.tree-trunk {
    position: absolute;
    left: 50%;
    bottom: 12px;
    transform: translateX(-50%);
    width: 48px;
    height: 65px;
    background: #81502e;
    border-radius: 5px;
}

.tree-star {
    position: absolute;
    top: 5px;
    left: 50%;
    transform: translateX(-50%);
    font-size: 34px;
    z-index: 3;
}

.ornament {
    position: absolute;
    transform: translate(-50%, -50%);
    z-index: 4;
    font-size: 19px;
    line-height: 1;
    filter: drop-shadow(0 1px 3px #000);
}

.tree-ground {
    position: absolute;
    bottom: 8px;
    left: 8%;
    width: 84%;
    height: 3px;
    background: #d4b66b;
    border-radius: 50%;
}

.memo-card {
    background: #19251e;
    border: 1px solid #354a39;
    border-radius: 14px;
    padding: 16px;
    margin-bottom: 12px;
}

.memo-meta {
    color: #b7c5b9;
    font-size: 13px;
}

.memo-title {
    color: #f5d77b;
    font-size: 19px;
    font-weight: bold;
    margin: 8px 0;
}

.memo-content {
    color: #eeeeee;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}

</style>
""", unsafe_allow_html=True)

# -------------------------
# 제목
# -------------------------
st.title("🎄 Memory Tree")
st.caption("작은 기억들이 모여 하나의 트리를 만듭니다.")

st.divider()

# -------------------------
# 닉네임 입력
# -------------------------
if not st.session_state.nickname:
    st.subheader("Memory Tree에 오신 것을 환영합니다!")

    with st.form("nickname_form"):
        nickname = st.text_input(
            "사용할 닉네임을 입력해주세요.",
            max_chars=15
        )

        enter = st.form_submit_button("입장하기")

        if enter:
            if nickname.strip():
                st.session_state.nickname = nickname.strip()
                st.rerun()
            else:
                st.warning("닉네임을 입력해주세요.")

    st.stop()

# -------------------------
# 사용자 정보
# -------------------------
col1, col2 = st.columns([3, 1])

with col1:
    st.write(f"👤 **{st.session_state.nickname}** 님, 환영합니다.")

with col2:
    with st.popover("닉네임 변경"):
        new_nickname = st.text_input(
            "새 닉네임",
            max_chars=15,
            key="new_nickname"
        )

        if st.button("변경하기"):
            if new_nickname.strip():
                st.session_state.nickname = new_nickname.strip()
                st.rerun()

# -------------------------
# 메모 작성
# -------------------------
st.subheader("✏️ 새로운 기억 남기기")

with st.form("memo_form"):
    title = st.text_input(
        "제목",
        max_chars=50,
        placeholder="기억하고 싶은 내용을 적어보세요."
    )

    content = st.text_area(
        "내용",
        max_chars=1000,
        height=120,
        placeholder="여기에 내용을 작성해주세요."
    )

    col1, col2 = st.columns(2)

    with col1:
        category = st.selectbox(
            "카테고리",
            CATEGORIES
        )

    with col2:
        ornament = st.selectbox(
            "트리 장식 선택",
            list(ORNAMENTS.keys())
        )

    submitted = st.form_submit_button("🎁 트리에 달기")

    if submitted:
        if title.strip() and content.strip():
            add_memo(
                st.session_state.nickname,
                st.session_state.user_id,
                title.strip(),
                content.strip(),
                category,
                ornament
            )
            st.session_state.page = 0
            st.success("새로운 기억이 트리에 추가되었습니다!")
            st.rerun()
        else:
            st.warning("제목과 내용을 모두 입력해주세요.")

st.divider()

# -------------------------
# 검색 및 정렬
# -------------------------
st.subheader("🔍 기억 검색하기")

col1, col2 = st.columns([2, 1])

with col1:
    search = st.text_input(
        "검색",
        placeholder="제목이나 내용의 키워드를 입력하세요.",
        key="memo_search"
    )

with col2:
    selected_category = st.selectbox(
        "카테고리 필터",
        ["전체"] + CATEGORIES
    )

sort = st.radio(
    "정렬 방식",
    ["최신순", "좋아요순"],
    horizontal=True
)

# -------------------------
# 메모 불러오기
# -------------------------
memos, total_count = get_memos(
    search,
    selected_category,
    sort
)

st.write(f"현재 검색 결과: **{total_count:,}개**")

# -------------------------
# 트리 표시
# -------------------------
st.subheader("🌲 나의 Memory Tree")

tree_memos = sorted(
    memos,
    key=lambda memo: (memo[8], memo[0]),
    reverse=True
)[:MAX_ORNAMENTS]

ornament_html = ""

for index, memo in enumerate(tree_memos):
    ornament_name = memo[6]
    emoji = ORNAMENTS.get(ornament_name, "🔴")

    row = index // 12
    column = index % 12

    # 각 줄이 트리의 삼각형 모양을 따르도록 배치
    spread = 18 + row * 19
    x = 50 - spread / 5.4 + (column / 11) * (spread / 2.7)
    y = 12 + row * 8.2

    # 장식 위치에 작은 변화를 주어 겹침을 줄임
    seed = int(hashlib.md5(str(memo[0]).encode()).hexdigest()[:6], 16)
    x += ((seed % 9) - 4) * 0.35
    y += (((seed // 9) % 7) - 3) * 0.25

    ornament_html += (
        f'<span class="ornament" '
        f'style="left:{x:.2f}%; top:{y:.2f}%;">'
        f'{emoji}</span>'
    )

st.markdown(
    f"""
    <div class="tree-container">
        <div class="tree-star">⭐</div>
        <div class="tree-shape"></div>
        {ornament_html}
        <div class="tree-trunk"></div>
        <div class="tree-ground"></div>
    </div>
    """,
    unsafe_allow_html=True
)

if total_count > MAX_ORNAMENTS:
    st.caption(
        f"트리에는 최근 메모 {MAX_ORNAMENTS}개까지 장식으로 표시됩니다. "
        "나머지 메모도 아래 목록에서 확인할 수 있습니다."
    )

st.divider()

# -------------------------
# 메모 목록 및 페이지 처리
# -------------------------
st.subheader("📜 메모 목록")

total_pages = max(1, math.ceil(total_count / PAGE_SIZE))

if st.session_state.page >= total_pages:
    st.session_state.page = total_pages - 1

start = st.session_state.page * PAGE_SIZE
page_memos = memos[start:start + PAGE_SIZE]

if not page_memos:
    st.info("아직 등록된 메모가 없습니다.")

for memo in page_memos:
    (
        memo_id,
        nickname,
        author_id,
        memo_title,
        memo_content,
        memo_category,
        memo_ornament,
        likes,
        created_at
    ) = memo

    safe_title = html.escape(memo_title)
    safe_content = html.escape(memo_content)
    safe_nickname = html.escape(nickname)

    st.markdown(
        f"""
        <div class="memo-card">
            <div class="memo-meta">
                {ORNAMENTS.get(memo_ornament, "🎄")}
                {safe_nickname}
                · {html.escape(memo_category)}
                · {html.escape(created_at)}
            </div>
            <div class="memo-title">{safe_title}</div>
            <div class="memo-content">{safe_content}</div>
        </div>
        """,
        unsafe_allow_html=True
    )

    col1, col2 = st.columns([1, 5])

    with col1:
        if st.button(
            f"❤️ {likes}",
            key=f"like_{memo_id}"
        ):
            like_memo(memo_id)
            st.rerun()

    with col2:
        # 본인이 작성한 게시물에만 삭제 버튼 표시
        if author_id == st.session_state.user_id:
            if st.button(
                "내 게시물 삭제",
                key=f"delete_{memo_id}"
            ):
                delete_my_memo(
                    memo_id,
                    st.session_state.user_id
                )
                st.rerun()

# -------------------------
# 페이지 이동
# -------------------------
if total_pages > 1:
    st.divider()

    col1, col2, col3 = st.columns([1, 2, 1])

    with col1:
        if st.button(
            "⬅ 이전",
            disabled=st.session_state.page == 0
        ):
            st.session_state.page -= 1
            st.rerun()

    with col2:
        st.markdown(
            f"<div style='text-align:center;'>"
            f"{st.session_state.page + 1} / {total_pages} 페이지"
            f"</div>",
            unsafe_allow_html=True
        )

    with col3:
        if st.button(
            "다음 ➡",
            disabled=st.session_state.page >= total_pages - 1
        ):
            st.session_state.page += 1
            st.rerun()

st.divider()

st.caption(
    "Memory Tree · 여러분의 기억으로 완성되는 크리스마스 트리 🎄"
)

