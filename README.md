# equipment-health-dashboard
AI-Based Equipment Health Monitoring Dashboard


import streamlit as st
import pandas as pd
import joblib
import matplotlib.pyplot as plt

from src.data_acquisition.data_loader import load_sensor_data

# Page configuration
st.set_page_config(
    page_title="Equipment Health Monitoring",
    page_icon="⚙️",
    layout="wide"
)

st.title("⚙️ AI-Based Equipment Health Monitoring Dashboard")
st.write("Predictive Maintenance using Machine Learning")

# Load model and dataset
@st.cache_resource
def load_model():
    return joblib.load("equipment_health_model.pkl")

@st.cache_data
def load_data():
    return load_sensor_data()

model = load_model()
df = load_data()

# Features used by the model
features = [
    "Type",
    "Air temperature [K]",
    "Process temperature [K]",
    "Rotational speed [rpm]",
    "Torque [Nm]",
    "Tool wear [min]"
]

# Predictions
X = df[features]
predictions = model.predict(X)

df["Predicted Failure"] = predictions

# Dashboard metrics
total_machines = len(df)
actual_failures = int(df["Machine failure"].sum())
predicted_failures = int(df["Predicted Failure"].sum())

col1, col2, col3 = st.columns(3)

col1.metric("Total Machines", total_machines)
col2.metric("Actual Failures", actual_failures)
col3.metric("Predicted Failure Risks", predicted_failures)

st.divider()

# Prediction chart
st.subheader("📊 Equipment Failure Prediction")

prediction_counts = df["Predicted Failure"].value_counts()
prediction_counts.index = [
    "Normal" if x == 0 else "Failure Risk"
    for x in prediction_counts.index
]

st.bar_chart(prediction_counts)

# Sensor data visualization
st.subheader("📈 Sensor Monitoring")

sensor = st.selectbox(
    "Select Sensor Parameter",
    [
        "Air temperature [K]",
        "Process temperature [K]",
        "Rotational speed [rpm]",
        "Torque [Nm]",
        "Tool wear [min]"
    ]
)

st.line_chart(df[sensor].head(100))

# Individual equipment prediction
st.subheader("🔍 Individual Equipment Health Check")

record_number = st.number_input(
    "Enter Equipment Record Number",
    min_value=0,
    max_value=len(df) - 1,
    value=0
)

equipment = df.iloc[[int(record_number)]]
result = model.predict(equipment[features])[0]

st.write("### Equipment Sensor Details")
st.dataframe(equipment[features])

if result == 1:
    st.error("⚠️ Failure Risk Detected! Maintenance Required.")
else:
    st.success("✅ Equipment is Operating Normally.")

st.caption("AI-Based Predictive Maintenance Prototype")
