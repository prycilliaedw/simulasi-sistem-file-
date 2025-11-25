# Simulasi-Sistem-File.
Kode Python ini adalah simulasi sistem file yang mengimplementasikan tiga operasi fundamental dalam manajemen sistem operasi dan disk: pencarian direktori, alokasi file menggunakan skema indexed, dan pembacaan file menggunakan skema linked.

import math
from collections import deque

# --- Data Simulasi Sistem File ---

# Struktur Direktori (Simulasi Tree)
class Node:
    def __init__(self, name, type="dir"):
        self.name = name
        self.type = type # 'dir' atau 'file'
        self.children = {} # Hanya digunakan jika type='dir'

# Inisialisasi Root Directory
root = Node("root")
root.children["etc"] = Node("etc")
root.children["home"] = Node("home")
root.children["bin"] = Node("bin")

home_dir = root.children["home"]
home_dir.children["user_a"] = Node("user_a")
home_dir.children["user_b"] = Node("user_b")

user_a_dir = home_dir.children["user_a"]
user_a_dir.children["data.txt"] = Node("data.txt", "file")
user_a_dir.children["report.pdf"] = Node("report.pdf", "file")

etc_dir = root.children["etc"]
etc_dir.children["config.ini"] = Node("config.ini", "file")

# Blok Disk (Simulasi)
BLOCK_SIZE = 1024 # Ukuran 1 KB
TOTAL_BLOCKS = 100
# Bitmap: True = Terpakai, False = Kosong
# Blok 0 dan 1 kita anggap terpakai untuk OS/Root Index
available_blocks = [True, True] + [False] * (TOTAL_BLOCKS - 2)

# Global Counter untuk melacak alokasi blok berikutnya
next_available_block = 2

# Simulasi Index Block (Untuk Indexed Allocation)
index_blocks_storage = {}

# Simulasi Linked File Header (Untuk Linked Allocation)
# {filename: start_block_number, total_bytes}
linked_file_headers = {
    "log_chain": {"start_block": 5, "total_bytes": 3 * BLOCK_SIZE - 4}
}
# Struktur rantai blok disk (nomor blok: [data, next_block_number])
linked_block_data = {
    5: [b'DataBlokA...', 6],
    6: [b'DataBlokB...', 7],
    7: [b'DataBlokC...', None]
}
# Catatan: Byte 'DataBlokX...' disederhanakan, data byte sebenarnya 1020 byte (1024 - 4 untuk pointer)

# ----------------------------------------------------------------------
# A. PENCARIAN FILE DALAM TREE-STRUCTURED DIRECTORY (DFS)
# ----------------------------------------------------------------------

def find_file_in_tree(root_node, target_filename):
    """
    Mencari file menggunakan algoritma Depth-First Search (DFS).
    Kompleksitas: O(N)
    """
    
    def dfs(current_node, current_path):
        # 1. Periksa Node Saat Ini
        if current_node.type == "file" and current_node.name == target_filename:
            return current_path

        # 2. Jika Node Adalah Direktori, Telusuri Child
        if current_node.type == "dir":
            # Urutan penelusuran diatur oleh urutan children
            for name, child_node in current_node.children.items():
                new_path = f"{current_path}/{name}"
                result = dfs(child_node, new_path)
                
                if result != "not found":
                    return result
        
        return "not found"

    # Edge Case: File ada di root
    if root_node.type == "file" and root_node.name == target_filename:
        return f"/{target_filename}"
        
    # Memulai DFS dari root
    return dfs(root_node, "")

# ----------------------------------------------------------------------
# B. ALOKASI FILE BARU DENGAN INDEXED ALLOCATION
# ----------------------------------------------------------------------

def get_free_block(count):
    """Mencari dan mengalokasikan sejumlah blok kosong."""
    global next_available_block
    allocated_blocks = []
    
    for i in range(count):
        # Simulasi pencarian blok kosong
        if next_available_block >= TOTAL_BLOCKS:
            return None # Gagal alokasi
        
        allocated_blocks.append(next_available_block)
        available_blocks[next_available_block] = True # Tandai terpakai
        next_available_block += 1
        
    return allocated_blocks

def indexed_allocation(file_size_bytes):
    """
    Algoritma alokasi Indexed.
    Kompleksitas: O(M), M adalah jumlah blok.
    """
    
    # 1. Hitung kebutuhan blok
    # Diasumsikan 4 byte untuk pointer, sisa 1020 byte untuk data
    DATA_SPACE_PER_BLOCK = BLOCK_SIZE 
    
    num_data_blocks = math.ceil(file_size_bytes / DATA_SPACE_PER_BLOCK)
    num_total_blocks = num_data_blocks + 1 # +1 untuk index block

    print(f"\n--- Alokasi Indexed: {file_size_bytes} Bytes ---")
    print(f"Kebutuhan Blok Data: {num_data_blocks}")
    print(f"Kebutuhan Total Blok (Data + Index): {num_total_blocks}")

    # Edge Case: Blok tidak cukup
    # Cek ketersediaan blok secara umum (simulasi)
    if num_total_blocks > available_blocks.count(False):
        return "Alokasi Gagal: Blok kosong tidak cukup."

    # 2. Alokasi Blok
    all_allocated = get_free_block(num_total_blocks)
    
    if not all_allocated:
        return "Alokasi Gagal: Blok tidak ditemukan (Fragmentasi/Keterbatasan Global)."

    # Pisahkan index block dan data blocks
    index_block_number = all_allocated[0]
    data_block_numbers = all_allocated[1:]
    
    # Simpan pointer di index block (simulasi)
    index_blocks_storage[index_block_number] = data_block_numbers
    
    return f"DIIZINKAN: Index Block #{index_block_number}, Data Blocks: {data_block_numbers}"

# ----------------------------------------------------------------------
# C. MEMBACA BYTE KE-N DARI FILE DENGAN LINKED ALLOCATION
# ----------------------------------------------------------------------

def read_byte_linked(filename, byte_offset):
    """
    Algoritma membaca byte ke-n (byte_offset) dari file linked.
    Kompleksitas: O(N), N adalah nomor blok yang harus diakses.
    """
    
    # 0. Inisialisasi dan Cek Header
    header = linked_file_headers.get(filename)
    if not header:
        return f"Gagal Baca: File '{filename}' tidak ditemukan di header."

    start_block = header["start_block"]
    total_file_bytes = header["total_bytes"]
    
    # Edge Case: Offset melebihi ukuran file
    if byte_offset >= total_file_bytes:
        return f"Gagal Baca: Offset {byte_offset} melebihi ukuran file total ({total_file_bytes})."

    # Diasumsikan 4 byte digunakan untuk pointer di akhir blok
    POINTER_SIZE = 4
    DATA_SPACE_PER_BLOCK = BLOCK_SIZE - POINTER_SIZE 
    
    current_block_number = start_block
    
    # 1. Hitung Blok yang Diperlukan (BlockIndex)
    block_index_needed = byte_offset // DATA_SPACE_PER_BLOCK
    
    # 2. Menelusuri Rantai Blok (Loop O(N))
    for i in range(block_index_needed + 1):
        if current_block_number is None:
            # Edge Case: Rantai putus sebelum mencapai offset
            return "Gagal Baca: Rantai blok terputus (NULL pointer sebelum offset tercapai)."

        # Ambil data blok saat ini
        block_data = linked_block_data.get(current_block_number)

        # Jika ini BUKAN blok terakhir yang kita cari
        if i < block_index_needed:
            # Pindah ke blok berikutnya
            current_block_number = block_data[1] # [1] adalah pointer berikutnya
        
        # Jika ini ADALAH blok yang kita cari, kita berhenti
        else:
            break
            
    # 3. Hitung Byte Offset di dalam Blok Terakhir
    byte_offset_dalam_blok = byte_offset % DATA_SPACE_PER_BLOCK
    
    # 4. Membaca Data (Simulasi)
    simulated_data_byte = block_data[0][byte_offset_dalam_blok:byte_offset_dalam_blok + 1]
    
    return f"Berhasil Baca: Byte ke-{byte_offset} ada di Blok #{current_block_number} pada posisi {byte_offset_dalam_blok}. Data Byte: {simulated_data_byte.decode('utf-8')}"

# ----------------------------------------------------------------------
# Fungsi Utama Input Pengguna
# ----------------------------------------------------------------------

def main():
    print("## SIMULASI OPERASI SISTEM FILE ##")
    
    while True:
        print("\nPilih Operasi:")
        print("1. Cari File (Tree-Structured Directory)")
        print("2. Alokasi File Baru (Indexed Allocation)")
        print("3. Baca Byte ke-n (Linked Allocation)")
        print("4. Keluar")
        
        choice = input("Masukkan pilihan (1/2/3/4): ").strip()
        
        if choice == '1':
            target = input("Masukkan Nama File yang dicari (misal: data.txt): ").strip()
            result = find_file_in_tree(root, target)
            print(f"\nHasil Pencarian untuk '{target}': {result}")
        
        elif choice == '2':
            try:
                size = int(input(f"Masukkan Ukuran File dalam Bytes (1 block = {BLOCK_SIZE} bytes): ").strip())
                result = indexed_allocation(size)
                print(result)
            except ValueError:
                print("Input ukuran harus berupa angka.")
        
        elif choice == '3':
            try:
                offset = int(input("Masukkan Byte Offset yang ingin dibaca (n): ").strip())
                result = read_byte_linked("log_chain", offset)
                print(result)
            except ValueError:
                print("Input offset harus berupa angka.")
        
        elif choice == '4':
            print("Simulasi selesai.")
            break
            
        else:
            print("Pilihan tidak valid.")

if __name__ == "__main__":
    main()
