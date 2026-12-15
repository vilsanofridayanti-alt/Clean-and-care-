import streamlit as st
import pandas as pd
from supabase import create_client

st.set_page_config(page_title="Clean & Care Laundry", page_icon="🫧", layout="wide")

SUPABASE_URL = "https://" + "qeohvdmdbisbeniijeup" + ".supabase.co"
SUPABASE_KEY = "sb_publishable_-lC9Yt2IWyvnmgINo7KPeQ_EPCeoNei"

@st.cache_resource
def init_supabase():
    return create_client(SUPABASE_URL, SUPABASE_KEY)

supabase = init_supabase()

st.title("🫧 Clean & Care Laundry")
st.caption("Bersih, Wangi, Cepat, dan Terpercaya — Sistem Manajemen Laundry")

# Ambil company_id pertama
comp_res = supabase.table("companies").select("id").limit(1).execute()
company_id = comp_res.data[0]["id"] if comp_res.data else None

# Ambil data pelanggan, layanan, dan transaksi
cust_res = supabase.table("customers").select("*").order("name").execute()
customers = cust_res.data or []

serv_res = supabase.table("services").select("*").execute()
services = serv_res.data or []

trans_res = supabase.table("transactions").select("*, customers(name), services(service_name)").order("created_at", desc=True).execute()
transactions = trans_res.data or []

# Ringkasan Statistik
total_transaksi = len(transactions)
total_berat = sum(float(t.get("quantity") or t.get("weight") or 0) for t in transactions)
total_pendapatan = sum(float(t.get("total_price") or 0) for t in transactions)

col1, col2, col3 = st.columns(3)
col1.metric("Total Transaksi", f"{total_transaksi}")
col2.metric("Total Berat Laundry", f"{total_berat:.1f} kg")
col3.metric("Total Pendapatan", f"Rp{total_pendapatan:,.0f}")

st.divider()

# Form Tambah Pelanggan & Catat Transaksi
left, right = st.columns(2)

with left:
    st.subheader("Tambah Pelanggan")
    with st.form("form_pelanggan", clear_on_submit=True):
        nama_pelanggan = st.text_input("Nama Pelanggan", placeholder="Contoh: Andi")
        no_hp = st.text_input("Nomor Telepon", placeholder="08xxxxxxxxxx")
        submit_cust = st.form_submit_button("Simpan Pelanggan")
        if submit_cust:
            if not nama_pelanggan:
                st.warning("Nama pelanggan wajib diisi.")
            else:
                res = supabase.table("customers").insert({
                    "company_id": company_id,
                    "name": nama_pelanggan,
                    "phone": no_hp
                }).execute()
                st.success("Pelanggan berhasil disimpan!")
                st.rerun()

with right:
    st.subheader("Catat Transaksi Laundry")
    with st.form("form_transaksi", clear_on_submit=True):
        cust_options = {f"{c['name']} ({c.get('phone', '-')})": c["id"] for c in customers}
        serv_options = {f"{s['service_name']} — Rp{float(s['price']):,.0f}/{s.get('unit', 'kg')}": s for s in services}

        pilih_cust = st.selectbox("Pilih Pelanggan", list(cust_options.keys()) if cust_options else ["Belum ada pelanggan"])
        pilih_serv = st.selectbox("Jenis Layanan", list(serv_options.keys()) if serv_options else ["Belum ada layanan"])
        jumlah = st.number_input("Berat / Jumlah", min_value=0.1, step=0.1, value=1.0)
        submit_trans = st.form_submit_button("Simpan Transaksi")

        if submit_trans:
            if not cust_options or not serv_options:
                st.error("Pastikan data pelanggan dan layanan sudah tersedia di Supabase.")
            else:
                serv_obj = serv_options[pilih_serv]
                total_harga = float(serv_obj["price"]) * float(jumlah)
                supabase.table("transactions").insert({
                    "company_id": company_id,
                    "customer_id": cust_options[pilih_cust],
                    "service_id": serv_obj["id"],
                    "quantity": jumlah,
                    "total_price": total_harga,
                    "status": "Proses"
                }).execute()
                st.success("Transaksi berhasil disimpan!")
                st.rerun()

st.divider()

# Tabel Daftar Transaksi
st.subheader("Daftar Transaksi")
if transactions:
    rows = []
    for t in transactions:
        rows.append({
            "ID": str(t["id"])[:6],
            "Tanggal": str(t.get("created_at", ""))[:10],
            "Pelanggan": (t.get("customers") or {}).get("name", "-"),
            "Layanan": (t.get("services") or {}).get("service_name", "-"),
            "Jumlah": t.get("quantity") or t.get("weight") or 0,
            "Total": f"Rp{float(t.get('total_price') or 0):,.0f}",
            "Status": t.get("status", "Proses")
        })
    st.dataframe(pd.DataFrame(rows), use_container_width=True, hide_index=True)
else:
    st.info("Belum ada transaksi tercatat.")

st.divider()

# Laporan Laba / Rugi Harian
st.subheader("Laporan Laba dan Rugi Harian")
c_biaya1, c_biaya2 = st.columns(2)
biaya_energi = c_biaya1.number_input("Listrik, Air, Gas (Rp)", min_value=0, step=1000, value=0)
biaya_bahan = c_biaya2.number_input("Deterjen & Parfum (Rp)", min_value=0, step=1000, value=0)

total_biaya = biaya_energi + biaya_bahan
laba_bersih = total_pendapatan - total_biaya

r1, r2, r3 = st.columns(3)
r1.metric("Total Pendapatan", f"Rp{total_pendapatan:,.0f}")
r2.metric("Total Biaya", f"Rp{total_biaya:,.0f}")
r3.metric("Hasil Bersih", f"Rp{laba_bersih:,.0f}")
