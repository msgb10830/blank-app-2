import streamlit as st

# 1. 기본 데이터 설정
menu = ['아메리카노', '카페라떼', '바닐라라떼', '딸기라떼']
price = [4000, 5000, 5500, 6000]

# 2. UI 레이아웃 설정
st.title('☕ msgb cafe')
st.markdown('---')

# 3. 메뉴 선택 (Selectbox 사용)
# 사용자가 메뉴 이름을 직접 보고 고를 수 있도록 구성했습니다.
selected_item = st.selectbox('메뉴를 선택해 주세요:', menu)

# 4. 수량 입력 (Number Input 사용)
count = st.number_input('수량을 입력하세요:', min_value=1, value=1, step=1)

# 5. 인덱스 찾기 및 계산
# 선택된 메뉴의 인덱스를 찾아 가격을 가져옵니다.
idx = menu.index(selected_item)
total_price = price[idx] * count

# 6. 결과 출력 및 결제 버튼
st.markdown('---')
if st.button('주문하기'):
    st.success(f'✅ 선택하신 메뉴는 **{selected_item}** 입니다.')
    st.info(f'💰 결제하실 금액은 **{total_price:,}원** 입니다.')