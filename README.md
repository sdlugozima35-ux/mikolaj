# mikolaj
%%writefile app.py
import streamlit as st
import matplotlib.pyplot as plt
import numpy as np

# Konfiguracja strony Streamlit
st.set_page_config(page_title="Wesołych Świąt!", page_icon="🎅", layout="centered")

st.title("Świąteczny Generator 🎅")
st.write("Dostosuj swojego Mikołaja za pomocą panelu bocznego!")

# Panel boczny do personalizacji
st.sidebar.header("Ustawienia wyglądu")
hat_color = st.sidebar.color_picker("Kolor czapki", "#D62229")
beard_color = st.sidebar.color_picker("Kolor brody i wąsów", "#FFFFFF")

# Tworzenie wykresu
fig, ax = plt.subplots(figsize=(8, 8))

# 1. Twarz (różowy okrąg)
face = plt.Circle((0, 0), 1, color='#FFD1B3', zorder=1)
ax.add_patch(face)

# 2. Broda (nakładające się okręgi o wybranym kolorze)
beard_positions = [
    (-0.6, -0.6), (-0.3, -0.8), (0, -0.9), (0.3, -0.8), (0.6, -0.6),
    (-0.8, -0.3), (-0.5, -0.5), (0.5, -0.5), (0.8, -0.3),
    (-0.2, -0.4), (0.2, -0.4), (0, -0.6)
]
for pos in beard_positions:
    beard_part = plt.Circle(pos, 0.35, color=beard_color, zorder=2)
    ax.add_patch(beard_part)

# 3. Oczy (czarne małe okręgi)
eye_left = plt.Circle((-0.25, 0.15), 0.06, color='black', zorder=3)
eye_right = plt.Circle((0.25, 0.15), 0.06, color='black', zorder=3)
ax.add_patch(eye_left)
ax.add_patch(eye_right)

# Błysk w oczach (małe białe kropki)
sparkle_left = plt.Circle((-0.23, 0.17), 0.02, color='white', zorder=4)
sparkle_right = plt.Circle((0.27, 0.17), 0.02, color='white', zorder=4)
ax.add_patch(sparkle_left)
ax.add_patch(sparkle_right)

# 4. Policzki (różowe elipsy)
cheek_left = plt.Circle((-0.45, -0.05), 0.12, color='#FF9999', alpha=0.6, zorder=3)
cheek_right = plt.Circle((0.45, -0.05), 0.12, color='#FF9999', alpha=0.6, zorder=3)
ax.add_patch(cheek_left)
ax.add_patch(cheek_right)

# 5. Nos (czerwony okrąg)
nose = plt.Circle((0, 0), 0.12, color='#E63946', zorder=5)
ax.add_patch(nose)

# 6. Czapka (polygon o wybranym kolorze)
hat_coords = np.array([[-0.9, 0.4], [0.9, 0.4], [0, 1.6]])
hat = plt.Polygon(hat_coords, color=hat_color, zorder=2)
ax.add_patch(hat)

# Pompon od czapki (koło o kolorze brody/wykończenia)
pompon = plt.Circle((0, 1.6), 0.15, color=beard_color, zorder=3)
ax.add_patch(pompon)

# Futrzane wykończenie czapki (pas o kolorze brody/wykończenia)
hat_brim_positions = np.linspace(-0.95, 0.95, 9)
for x in hat_brim_positions:
    brim_part = plt.Circle((x, 0.4), 0.14, color=beard_color, zorder=3)
    ax.add_patch(brim_part)

# 7. Wąsy (dwie elipsy o kolorze brody)
mustache_left = plt.Polygon(np.array([[-0.4, -0.1], [0, -0.05], [0, -0.25]]), color=beard_color, zorder=4)
mustache_right = plt.Polygon(np.array([[0.4, -0.1], [0, -0.05], [0, -0.25]]), color=beard_color, zorder=4)
ax.add_patch(mustache_left)
ax.add_patch(mustache_right)

# Konfiguracja osi i wyświetlania
ax.set_xlim(-1.5, 1.5)
ax.set_ylim(-1.5, 2.0)
ax.set_aspect('equal')
ax.axis('off')

# Tło i tytuł na wykresie
fig.patch.set_facecolor('#1A365D')
plt.title("Wesołych Świąt!", fontsize=20, color='white', pad=20, fontweight='bold')

# Wyświetlenie wykresu w Streamlit
st.pyplot(fig)
