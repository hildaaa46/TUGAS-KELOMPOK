# TUGAS-KELOMPOK
# AHMAD ROSIHAN EFENDI
# M.ASROR RAMDHANI
# M. GILANG MALIK
# M. NUR HAPIZIN
# M. ZAKI ISMAIL


from collections import deque

class RestoranCepatSaji:
    def __init__(self):
        self.antrian = deque()
        self.history = []  # Stack untuk fitur undo

    def tambah_pesanan(self, nama, tipe):
        pesanan = {"nama": nama, "tipe": tipe}
        if tipe.upper() == "VIP":
            self.antrian.appendleft(pesanan) # Masuk ke depan (prioritas)
            print(f"Pelanggan VIP {nama} berhasil ditambahkan di depan antrian.")
        else:
            self.antrian.append(pesanan) # Masuk ke belakang (normal)
            print(f"Pelanggan Biasa {nama} berhasil masuk antrian.")
        
        self.history.append(pesanan)

    def undo_pesanan(self):
        if not self.history:
            print("Tidak ada pesanan untuk dibatalkan.")
            return
        
        pesanan_batal = self.history.pop()
        if pesanan_batal in self.antrian:
            self.antrian.remove(pesanan_batal)
            print(f"Pesanan {pesanan_batal['nama']} telah dibatalkan (Undo).")

    def proses_dapur(self):
        if not self.antrian:
            print("Antrian kosong, koki bisa istirahat.")
            return
        
        diproses = self.antrian.popleft()
        print(f"Dapur sedang memproses pesanan: {diproses['nama']} ({diproses['tipe']})")

# --- Simulasi Penggunaan ---
restoran = RestoranCepatSaji()

restoran.tambah_pesanan("Andi", "Biasa")
restoran.tambah_pesanan("Budi", "Biasa")
restoran.tambah_pesanan("Citra", "VIP") # Citra akan mendahului Andi & Budi

print(f"Urutan Antrian Saat Ini: {[p['nama'] for p in restoran.antrian]}")

restoran.undo_pesanan() # Membatalkan pesanan terakhir (Citra)
restoran.proses_dapur() # Memproses Andi
