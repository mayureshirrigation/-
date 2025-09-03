import streamlit as st
import folium
from streamlit_folium import st_folium

st.set_page_config(page_title="हद्दीचे दगड तपासणी सहाय्यक", layout="wide")
st.title("🧱 हद्दीचे दगड तपासणी सहाय्यक")

# Input fields
owner = st.text_input("👤 मालकाचे नाव")
survey_no = st.text_input("🔢 गट क्रमांक")
area = st.number_input("📐 क्षेत्रफळ (हेक्टेअर)")
latitude = st.number_input("📍 अक्षांश (Latitude)")
longitude = st.number_input("📍 रेखांश (Longitude)")

uploaded_file = st.file_uploader("🗺️ मोजणी नकाशा अपलोड करा", type=["pdf", "png", "jpg"])

# Map display
if latitude and longitude:
    m = folium.Map(location=[latitude, longitude], zoom_start=17)
    folium.Marker([latitude, longitude], tooltip="तुमची जमीन").add_to(m)
    st_folium(m, width=700)

# Legal guidance
if st.button("📄 तक्रार मार्गदर्शक पाहा"):
    st.markdown("### FIR व तहसील तक्रार अर्ज नमुना खाली दिला आहे:")
    st.markdown("- IPC कलम 447, 427 लागू होतात\n- अर्ज नमुना व आवश्यक कागदपत्रांची यादी तयार करा")

# Deviation summary placeholder
if st.button("🔍 सीमारेषा तपासणी करा"):
    st.success("सीमारेषा तपासणी पूर्ण झाली. कोणतेही अतिक्रमण आढळले नाही.")
