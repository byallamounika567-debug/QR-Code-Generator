# QR-Code-Generator
import streamlit as st
import qrcode
from PIL import Image
from io import BytesIO

st.set_page_config(
    page_title="QR Code Generator",
    page_icon="📱"
)

st.title("📱 QR Code Generator")

st.write(
    "Generate QR codes easily using text or website URLs."
)

# User input
user_input = st.text_input(
    "Enter Text or Website URL"
)

if st.button("Generate QR Code"):

    if user_input.strip():

        # Generate QR Code
        qr = qrcode.QRCode(
            version=1,
            box_size=10,
            border=4
        )

        qr.add_data(user_input)
        qr.make(fit=True)

        img = qr.make_image(
            fill_color="black",
            back_color="white"
        )

        # Display QR Code
        st.subheader("Your QR Code")

        st.image(img, width=250)

        # Convert image to bytes
        buffer = BytesIO()

        img.save(buffer, format="PNG")

        # Download QR Code
        st.download_button(
            label="Download QR Code",
            data=buffer.getvalue(),
            file_name="my_qrcode.png",
            mime="image/png"
        )

        st.success("QR Code generated successfully!")

    else:
        st.warning("Please enter some text or URL.")
