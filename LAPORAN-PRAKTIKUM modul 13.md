# <h1 align="center">Laporan Praktikum Modul 13 - MULTI LINKED LIST</h1>
<p align="center">muh rifqi irwanto - 109082500016</p>

## Dasar Teori

### A. Mengapa Perlu Linked List?
*Array* menyimpan data berderet pada blok memori yang bersebelahan dan ukurannya sudah ditentukan sejak awal. Akibatnya, menyisipkan satu elemen di tengah *array* berarti menggeser semua elemen sesudahnya, dan kalau ruangnya habis kita harus membuat *array* baru yang lebih besar. *Linked list* menyelesaikan masalah itu dengan cara lain: data dibungkus dalam *node* yang boleh tersebar di mana saja di memori, dan tiap *node* menyimpan alamat *node* yang terhubung dengannya. Dengan begitu daftar dapat memanjang atau memendek selama program berjalan hanya dengan mengubah sambungan [1]. Gambarannya mirip rangkaian gerbong kereta: gerbong bisa ditambah atau dilepas tanpa memindahkan gerbong lain, cukup mengubah kaitannya.

Ada harga yang harus dibayar. *Linked list* tidak bisa langsung melompat ke elemen ke-*n* seperti *array*, karena pencarian harus dimulai dari *node* pertama dan menyusuri sambungan satu per satu. Setiap *node* juga memakan memori tambahan untuk menyimpan *pointer*.

### B. Tiga Bentuk Linked List
Selain bentuk dasarnya, *linked list* punya beberapa varian yang dibedakan oleh cara *node* saling menunjuk.

| Jenis | Isi *pointer* tiap *node* | Arah telusur | Akhir list |
|---|---|---|---|
| *Single linked list* | *next* | maju saja | *node* terakhir menunjuk *NULL* |
| *Double linked list* | *next* dan *prev* | maju dan mundur | kedua ujung menunjuk *NULL* |
| *Circular linked list* | *next* | berputar terus | *node* terakhir menunjuk kembali ke *node* pertama |

*Double linked list* memudahkan penghapusan karena alamat *node* sebelumnya sudah tersedia, tetapi memakai dua *pointer* per *node*. Pada *circular linked list*, penelusuran tidak boleh bergantung pada *NULL* sebagai tanda berhenti sebab daftar itu tidak berujung, sehingga perulangan harus dihentikan ketika kembali ke *node* awal.

### C. Multi Linked List
*Multi linked list* adalah gabungan beberapa *list* yang saling berkait. *List* utama disebut *list* induk, dan setiap *node* induk memiliki satu *list* lain di dalamnya yang disebut *list* anak. Contohnya sebuah restoran: kategori menu menjadi induk, dan tiap kategori memegang daftar makanannya sendiri sebagai anak. Contoh lain adalah jurusan dengan daftar mahasiswanya [1].

Dalam kode, *node* induk berisi data induk, *pointer* ke induk berikutnya (dan sebelumnya bila *double*), serta sebuah *list* anak lengkap dengan *first* dan *last*-nya. Jadi struktur ini punya dua arah sambungan: ke samping antar induk, dan ke bawah menuju anak-anaknya. Keuntungannya, data induk cukup disimpan sekali saja, tidak perlu diulang pada setiap anak seperti kalau semua data dijejalkan ke satu *list*.

### D. Operasi dan Hal yang Perlu Diwaspadai
Operasi pada *list* induk sama dengan *list* biasa, yaitu *insert* di awal, di akhir, atau setelah elemen tertentu, *delete*, *find*, dan *print*. Perbedaannya terletak pada elemen anak:

- **Menambah anak.** *Node* induk tujuan harus ditemukan lebih dulu, baru *node* anak disisipkan ke *list* anak milik induk tersebut.
- **Mencari anak.** Bila induknya tidak diketahui, pencarian harus memeriksa induk satu per satu dan di setiap induk menelusuri anak-anaknya (dua perulangan bersarang). Semakin banyak data, semakin lama prosesnya.
- **Menghapus anak.** Cukup menyambung ulang *pointer* di dalam *list* anak, lalu melepaskan memori *node* itu.
- **Menghapus induk.** Urutannya penting: semua anak dibebaskan terlebih dahulu, baru induknya. Jika induk langsung dihapus, anak-anaknya tidak lagi bisa dijangkau tetapi memorinya tetap terpakai (*memory leak*).
- **Mencetak.** Hasilnya berbentuk perulangan bersarang, yaitu untuk tiap induk dicetak seluruh anaknya.

Pada semua operasi, kasus khusus seperti *list* kosong, *list* dengan satu elemen, dan penyisipan atau penghapusan di ujung *list* perlu ditangani secara terpisah supaya *pointer first* dan *last* tetap benar.

## Guided 

### 1. mll.h

```C++
#ifndef MLL_H
#define MLL_H

#include <iostream>
#include <string>

using namespace std;

struct DataMakanan
{
    string idMakanan;
    string namaMakanan;
    float harga;
};

struct KategoriMakanan
{
    string idKategori;
    string namaKategori;
};

typedef struct nodeParent *NodeParent;
typedef struct nodeChild *NodeChild;

struct nodeChild
{
    DataMakanan isidata;
    NodeChild next;
    NodeChild prev;
};

struct listAnak
{
    NodeChild first;
    NodeChild last;
};

struct nodeParent
{
    KategoriMakanan isidata;
    NodeParent next;
    NodeParent prev;
    listAnak L_Anak;
};

struct listInduk
{
    NodeParent first;
    NodeParent last;
};

// isEmpty & create list
bool isEmptyInduk(listInduk LInduk);
bool isEmptyAnak(listAnak LAnak);
void createListInduk(listInduk &LInduk);
void createListAnak(listAnak &LAnak);

// alokasi & dealokasi
NodeParent alokasiNodeParent(string idKategori, string namaKategori);
NodeChild alokasiNodeChild(string idMakanan, string namaMakanan, float harga);
void dealokasiNodeChild(NodeChild &nodeAnak);
void dealokasiNodeParent(NodeParent &nodeInduk);

// operasi pada parent
void insertFirstParent(listInduk &LInduk, NodeParent nodeBaruParent);
void insertLastParent(listInduk &LInduk, NodeParent nodeBaruParent);
void insertAfterParent(listInduk &LInduk, NodeParent nodeBaruParent, NodeParent nodePrevParent);
void deleteFirstParent(listInduk &LInduk);
void deleteLastParent(listInduk &LInduk);
void deleteAfterParent(listInduk &LInduk, NodeParent nodePrev);
void findParentByID(listInduk &LInduk, string IDCari);
void updateDataParentByID(listInduk &LInduk, string IDCari, string newNamaKategori);

// operasi pada child
void insertFirstChild(listAnak &LAnak, NodeChild nodeBaruChild);
void insertLastChild(listAnak &LAnak, NodeChild nodeBaruChild);
void insertAfterChild(listAnak &LAnak, NodeChild nodeBaruChild, NodeChild nodePrevChild);
void deleteFirstChild(listAnak &LAnak);
void deleteLastChild(listAnak &LAnak);
void deleteAfterChild(listAnak &LAnak, NodeChild nodePrev);
void findChildByID(listInduk &LInduk, string IDCari);
void updateDataChildByID(listInduk &LInduk, string IDCari, string newNamaMakanan, float newHarga);

// operasi print
void printStrukturMLL(listInduk &LInduk);
void printListInduk(listInduk &LInduk);
void printListAnak(listInduk &LInduk, NodeParent nodeInduk);

// operasi hapus list
void hapusListInduk(listInduk &LInduk);
void hapusListAnak(listAnak &LAnak);

#endif
```
Di mll.h saya menyusun struktur dua lapis. Lapis bawah adalah nodeChild, yang membungkus DataMakanan (id, nama, harga) dan memiliki penunjuk next serta prev. Lapis atas adalah nodeParent, yang membungkus KategoriMakanan dan selain next dan prev juga memiliki satu anggota bertipe listAnak, sehingga setiap kategori otomatis punya daftar menunya sendiri. Struct listAnak dan listInduk hanya berisi first dan last sebagai kepala masing-masing list. Selebihnya adalah prototipe fungsi yang dikelompokkan menurut tugasnya: cek kosong dan pembuatan list, alokasi, operasi induk, operasi anak, pencetakan, dan penghapusan list.

### 2. mll.cpp

```C++
#include "mll.h"
#include <iostream>
#include <string>

using namespace std;

// isEmpty & create list
bool isEmptyInduk(listInduk LInduk)
{
    if (LInduk.first == NULL)
    {
        return true;
    }
    else
    {
        return false;
    }
}

bool isEmptyAnak(listAnak LAnak)
{
    if (LAnak.first == NULL) 
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createListInduk(listInduk &LInduk)
{
    LInduk.first = LInduk.last = NULL;
}

void createListAnak(listAnak &LAnak)
{
    LAnak.first = LAnak.last = NULL;
}

// alokasi & dealokasi
NodeParent alokasiNodeParent(string idKategori, string namaKategori)
{
    NodeParent nodeBaruParent = new nodeParent;
    nodeBaruParent->isidata.idKategori = idKategori;
    nodeBaruParent->isidata.namaKategori = namaKategori;
    nodeBaruParent->next = NULL;
    nodeBaruParent->prev = NULL;
    createListAnak(nodeBaruParent->L_Anak);
    return nodeBaruParent;
}

NodeChild alokasiNodeChild(string idMakanan, string namaMakanan, float harga)
{
    NodeChild nodeBaruChild = new nodeChild;
    nodeBaruChild->isidata.idMakanan = idMakanan;
    nodeBaruChild->isidata.namaMakanan = namaMakanan;
    nodeBaruChild->isidata.harga = harga;
    nodeBaruChild->next = NULL;
    nodeBaruChild->prev = NULL;
    return nodeBaruChild;
}

void dealokasiNodeChild(NodeChild &nodeAnak)
{
    if (nodeAnak != NULL)
    {
        nodeAnak->next = nodeAnak->prev = NULL;
        delete nodeAnak;
        nodeAnak = NULL;
    }
}

void dealokasiNodeParent(NodeParent &nodeInduk)
{
    if (nodeInduk != NULL)
    {
        nodeInduk->next = nodeInduk->prev = NULL;
        delete nodeInduk;
        nodeInduk = NULL;
    }
}

// operasi pada parent
void insertFirstParent(listInduk &LInduk, NodeParent nodeBaruParent)
{
    if (isEmptyInduk(LInduk) == true)
    {
        LInduk.first = LInduk.last = nodeBaruParent;
    }
    else
    {
        nodeBaruParent->next = LInduk.first;
        LInduk.first->prev = nodeBaruParent;
        LInduk.first = nodeBaruParent;
    }
    cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam urutan pertama di list Induk!" << endl;
}

void insertLastParent(listInduk &LInduk, NodeParent nodeBaruParent)
{
    if (isEmptyInduk(LInduk) == true)
    {
        LInduk.first = LInduk.last = nodeBaruParent;
    }
    else
    {
        nodeBaruParent->prev = LInduk.last;
        LInduk.last->next = nodeBaruParent;
        LInduk.last = nodeBaruParent;
    }
    cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam urutan terakhir di list Induk!" << endl;
}

void insertAfterParent(listInduk &LInduk, NodeParent nodeBaruParent, NodeParent nodePrevParent)
{
    if (nodePrevParent == NULL)
    {
        cout << "Node Prev Parent tidak valid!" << endl;
    }
    else
    {
        if (nodePrevParent == LInduk.last)
        {
            insertLastParent(LInduk, nodeBaruParent);
            return;
        }
        else
        {
            nodeBaruParent->next = nodePrevParent->next;
            nodeBaruParent->prev = nodePrevParent;
            (nodePrevParent->next)->prev = nodeBaruParent;
            nodePrevParent->next = nodeBaruParent;
            cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam list induk setelah node parent " << nodePrevParent->isidata.namaKategori << endl;
        }
    }
}

void deleteFirstParent(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeHapus = LInduk.first;
        if (LInduk.first == LInduk.last)
        { // KASUS KHUSUS 1 ELEMEN
            LInduk.first = NULL;
            LInduk.last = NULL;
        }
        else
        {
            LInduk.first = LInduk.first->next;
            LInduk.first->prev = NULL;
            nodeHapus->next = NULL;
        }
        if (nodeHapus->L_Anak.first != NULL)
        {
            hapusListAnak(nodeHapus->L_Anak);
        }
        dealokasiNodeParent(nodeHapus);
        cout << "Node pertama list induk berhasil dihapus beserta anak-anaknya!" << endl;
    }
}

void deleteLastParent(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeHapus = LInduk.last;
        if (LInduk.first == LInduk.last)
        {
            LInduk.first = NULL;
            LInduk.last = NULL;
        }
        else
        {
            LInduk.last = LInduk.last->prev;
            nodeHapus->prev = NULL;
            LInduk.last->next = NULL;
        }
        if (nodeHapus->L_Anak.first != NULL)
        {
            hapusListAnak(nodeHapus->L_Anak);
        }
        dealokasiNodeParent(nodeHapus);
        cout << "Node terakhir list induk berhasil dihapus beserta anak-anaknya!" << endl;
    }
}

void deleteAfterParent(listInduk &LInduk, NodeParent nodePrev)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        if (nodePrev != NULL && nodePrev->next != NULL)
        {
            NodeParent nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            if (nodeHapus->next != NULL)
            {
                (nodeHapus->next)->prev = nodePrev;
            }
            else
            {
                LInduk.last = nodePrev;
            }
            nodeHapus->next = NULL;
            if (nodeHapus->L_Anak.first != NULL)
            {
                hapusListAnak(nodeHapus->L_Anak);
            }
            dealokasiNodeParent(nodeHapus);
            cout << "Node parent setelah node " << nodePrev->isidata.namaKategori << " berhasil dihapus beserta anak-anaknya!" << endl;
        }
        else
        {
            cout << "Node prev tidak valid!" << endl;
        }
    }
}

void findParentByID(listInduk &LInduk, string IDCari)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantu = LInduk.first;
        int index = 1;
        int ketemu = false;
        while (nodeBantu != NULL)
        {
            if (nodeBantu->isidata.idKategori == IDCari)
            {
                cout << "Data ID parent ditemukan pada list induk posisi ke-" << index << "!" << endl;
                cout << "ID : " << nodeBantu->isidata.idKategori << endl;
                cout << "Posisi dalam list induk : posisi ke-" << index << endl;
                cout << "Nama Kategori : " << nodeBantu->isidata.namaKategori << endl;
                ketemu = true;
                break;
            }
            else
            {
                nodeBantu = nodeBantu->next;
                index++;
            }
        }
        if (!ketemu)
        {
            cout << "Data ID parent tidak ditemukan didalam list induk!" << endl;
        }
    }
}

void updateDataParentByID(listInduk &LInduk, string IDCari, string newNamaKategori)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantu = LInduk.first;
        bool ketemu = false;
        while (nodeBantu != NULL)
        {
            if (nodeBantu->isidata.idKategori == IDCari)
            {
                // Proses Update
                nodeBantu->isidata.namaKategori = newNamaKategori;
                cout << "Update Parent Berhasil!" << endl;
                cout << "Node parent dengan ID " << IDCari << " berhasil diupdate menjadi : " << endl;
                cout << "Nama Kategori baru  : " << newNamaKategori << endl;
                ketemu = true;
                break;
            }
            else
            {
                nodeBantu = nodeBantu->next;
            }
        }
        if (!ketemu)
        {
            cout << "Parent dengan ID " << IDCari << " tidak ditemukan" << endl;
        }
    }
}

// operasi pada child
void insertFirstChild(listAnak &LAnak, NodeChild nodeBaruChild)
{
    if (isEmptyAnak(LAnak))
    {
        LAnak.first = LAnak.last = nodeBaruChild;
    }
    else
    {
        nodeBaruChild->next = LAnak.first;
        LAnak.first->prev = nodeBaruChild;
        LAnak.first = nodeBaruChild;
    }
    cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam urutan pertama di list Anak!" << endl;
}

void insertLastChild(listAnak &LAnak, NodeChild nodeBaruChild)
{
    if (isEmptyAnak(LAnak))
    {
        LAnak.first = LAnak.last = nodeBaruChild;
    }
    else
    {
        nodeBaruChild->prev = LAnak.last;
        LAnak.last->next = nodeBaruChild;
        LAnak.last = nodeBaruChild;
    }
    cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam urutan terakhir di list Anak!" << endl;
}

void insertAfterChild(listAnak &LAnak, NodeChild nodeBaruChild, NodeChild nodePrevChild)
{
    if (nodePrevChild == NULL)
    {
        cout << "Node Prev Parent tidak valid!" << endl;
    }
    else
    {
        if (nodePrevChild == LAnak.last)
        {
            insertLastChild(LAnak, nodeBaruChild);
            return;
        }
        else
        {
            nodeBaruChild->next = nodePrevChild->next;
            nodeBaruChild->prev = nodePrevChild;
            (nodePrevChild->next)->prev = nodeBaruChild;
            nodePrevChild->next = nodeBaruChild;
            cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam list anak setelah node child " << nodePrevChild->isidata.namaMakanan << endl;
        }
    }
}

void deleteFirstChild(listAnak &LAnak)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List anak kosong!" << endl;
    }
    else
    {
        NodeChild nodeHapus = LAnak.first;
        if (LAnak.first == LAnak.last)
        { // KASUS KHUSUS 1 ELEMEN
            LAnak.first = NULL;
            LAnak.last = NULL;
        }
        else
        {
            LAnak.first = LAnak.first->next;
            LAnak.first->prev = NULL;
            nodeHapus->next = NULL;
        }
        dealokasiNodeChild(nodeHapus);
        cout << "Node pertama list anak berhasil dihapus!" << endl;
    }
}

void deleteLastChild(listAnak &LAnak)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List anak kosong!" << endl;
    }
    else
    {
        NodeChild nodeHapus = LAnak.last;
        if (LAnak.first == LAnak.last)
        {
            LAnak.first = NULL;
            LAnak.last = NULL;
        }
        else
        {
            LAnak.last = LAnak.last->prev;
            nodeHapus->prev = NULL;
            LAnak.last->next = NULL;
        }
        dealokasiNodeChild(nodeHapus);
        cout << "Node terakhir list anak berhasil dihapus!" << endl;
    }
}

void deleteAfterChild(listAnak &LAnak, NodeChild nodePrev)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        if (nodePrev != NULL && nodePrev->next != NULL)
        {
            NodeChild nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            if (nodeHapus->next != NULL)
            {
                (nodeHapus->next)->prev = nodePrev;
            }
            else
            {
                LAnak.last = nodePrev;
            }
            nodeHapus->next = NULL;
            dealokasiNodeChild(nodeHapus);
            cout << "Node child setelah node " << nodePrev->isidata.namaMakanan << " berhasil dihapus!" << endl;
        }
        else
        {
            cout << "Node prev tidak valid!" << endl;
        }
    }
}

void findChildByID(listInduk &LInduk, string IDCari)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int indexParent = 1;
        int ketemu = false;
        while (nodeBantuParent != NULL)
        {
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            int indexChild = 1;
            while (nodeBantuChild != NULL)
            {
                if (nodeBantuChild->isidata.idMakanan == IDCari)
                {
                    cout << "Data ID child ditemukan pada list anak dari node parent " << nodeBantuParent->isidata.namaKategori << " pada posisi ke-" << indexChild << "!" << endl;
                    cout << "--- Data Child ---" << endl;
                    cout << "ID Child : " << nodeBantuChild->isidata.idMakanan << endl;
                    cout << "Posisi dalam list anak : posisi ke-" << indexChild << endl;
                    cout << "Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                    cout << "Harga : " << nodeBantuChild->isidata.harga << endl;
                    cout << "---------------------------" << endl;
                    cout << "--- Data Parent ---" << endl;
                    cout << "ID Parent : " << nodeBantuParent->isidata.idKategori << endl;
                    cout << "Posisi dalam list induk : posisi ke-" << indexParent << endl;
                    cout << "Nama kategori : " << nodeBantuParent->isidata.namaKategori << endl;
                    ketemu = true;
                    break;
                }
                else
                {
                    nodeBantuChild = nodeBantuChild->next;
                    indexChild++;
                }
            }
            if (ketemu)
            {
                break;
            }
            else
            {
                nodeBantuParent = nodeBantuParent->next;
                indexParent++;
            }
        }
        if (!ketemu)
        {
            cout << "Data ID child tidak ditemukan didalam list anak!" << endl;
        }
    }
}

void updateDataChildByID(listInduk &LInduk, string IDCari, string newNamaMakanan, float newHarga)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        bool ketemu = false;
        // Loop Parent (karena child ada di dalam parent)
        while (nodeBantuParent != NULL)
        {
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            // Loop Child
            while (nodeBantuChild != NULL)
            {
                if (nodeBantuChild->isidata.idMakanan == IDCari)
                {
                    // Proses Update
                    nodeBantuChild->isidata.namaMakanan = newNamaMakanan;
                    nodeBantuChild->isidata.harga = newHarga;
                    cout << "Update Child Berhasil!" << endl;
                    cout << "Lokasi : Ada di dalam Parent " << nodeBantuParent->isidata.namaKategori << endl;
                    cout << "Node child dengan ID " << IDCari << " berhasil diupdate menjadi : " << endl;
                    cout << "Nama Makanan Baru  : " << newNamaMakanan << endl;
                    cout << "Harga Baru : " << newHarga << endl;
                    ketemu = true;
                    break; // Break loop child
                }
                else
                {
                    nodeBantuChild = nodeBantuChild->next;
                }
            }
            if (ketemu)
            {
                break; // Break loop parent jika sudah ketemu di dalam
            }
            else
            {
                nodeBantuParent = nodeBantuParent->next;
            }
        }
        if (!ketemu)
        {
            cout << "Child dengan ID " << IDCari << " tidak ditemukan di parent manapun." << endl;
        }
    }
}

// operasi print
void printStrukturMLL(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk))
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int indexParent = 1;
        while (nodeBantuParent != NULL)
        {
            cout << "=== Parent " << indexParent << " ===" << endl;
            cout << "ID Kategori : " << nodeBantuParent->isidata.idKategori << endl;
            cout << "Nama Kategori : " << nodeBantuParent->isidata.namaKategori << endl;

            // print list anak dari node parentnya
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            if (nodeBantuChild == NULL)
            {
                cout << "  (tidak ada child)" << endl;
            }
            else
            {
                int indexChild = 1;
                while (nodeBantuChild != NULL)
                {
                    cout << "  - Child " << indexChild << " :" << endl;
                    cout << "      ID Makanan : " << nodeBantuChild->isidata.idMakanan << endl;
                    cout << "      Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                    cout << "      Harga : " << nodeBantuChild->isidata.harga << endl;
                    nodeBantuChild = nodeBantuChild->next;
                    indexChild++;
                }
            }
            cout << "---------------------------" << endl;
            nodeBantuParent = nodeBantuParent->next;
            indexParent++;
        }
    }
}

void printListInduk(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk))
    {
        cout << "List induk Kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int index = 1;
        while (nodeBantuParent != NULL)
        {
            cout << "=== Parent " << index << " ===" << endl;
            cout << "ID Kategori : " << nodeBantuParent->isidata.idKategori << endl;
            cout << "Nama Kategori : " << nodeBantuParent->isidata.namaKategori << endl;
            cout << "---------------------------" << endl;
            nodeBantuParent = nodeBantuParent->next;
            index++;
        }
    }
}

void printListAnak(listInduk &LInduk, NodeParent nodeInduk)
{
    if (isEmptyInduk(LInduk) == true || nodeInduk == NULL)
    {
        cout << "List induk kosong atau node induk tidak valid!" << endl;
    }
    else
    {
        NodeChild nodeBantuChild = nodeInduk->L_Anak.first;
        if (nodeBantuChild == NULL)
        {
            cout << "node parent " << nodeInduk->isidata.namaKategori << " tidak memiliki list anak!" << endl;
        }
        else
        {
            cout << "=== List Anak Node Parent " << nodeInduk->isidata.namaKategori << " ===" << endl;
            int index = 1;
            while (nodeBantuChild != NULL)
            {
                cout << "Child " << index << " :" << endl;
                cout << "ID Makanan : " << nodeBantuChild->isidata.idMakanan << endl;
                cout << "Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                cout << "Harga : " << nodeBantuChild->isidata.harga << endl;
                cout << "---------------------------" << endl;
                nodeBantuChild = nodeBantuChild->next;
                index++;
            }
        }
    }
}

// operasi hapus list
void hapusListInduk(listInduk &LInduk)
{
    NodeParent nodeBantu = LInduk.first;
    while (nodeBantu != NULL)
    {
        NodeParent nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        // panggil prosedur hapusListAnak() untuk menghapus child-child nya
        hapusListAnak(nodeHapus->L_Anak);
        dealokasiNodeParent(nodeHapus);
    }
    LInduk.first = LInduk.last = NULL;
}

void hapusListAnak(listAnak &LAnak)
{
    NodeChild nodeBantu = LAnak.first;
    while (nodeBantu != NULL)
    {
        NodeChild nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        dealokasiNodeChild(nodeHapus);
    }
    LAnak.first = LAnak.last = NULL;
}
```
Isi mll.cpp mengikuti pengelompokan di header. Fungsi alokasiNodeParent selalu memanggil createListAnak sehingga induk baru langsung memiliki list anak yang kosong. Fungsi insert pada induk dan anak masing-masing menangani tiga keadaan: list masih kosong, penyisipan di ujung, dan penyisipan di tengah; khusus insertAfter, jika elemen acuannya adalah yang terakhir maka pekerjaannya diserahkan ke insertLast. Fungsi delete pada induk memanggil hapusListAnak sebelum membebaskan node induk, sedangkan delete pada anak hanya menyambung ulang pointer. Pencarian dan pembaruan berdasarkan ID dikerjakan dengan perulangan bersarang (induk lalu anak) dan menampilkan posisi data yang ditemukan. Terakhir ada tiga fungsi cetak serta hapusListInduk dan hapusListAnak untuk mengosongkan seluruh isi.

### 3. main.cpp

```C++
#include "mll.h"
#include <iostream>

using namespace std;

int main()
{
    // 1. Inisialisasi List
    listInduk L;
    createListInduk(L);
    cout << "=== MENU RESTORAN DIBUAT ===" << endl
         << endl;

    // 2. Membuat Data Parent (Kategori Makanan)
    // Kita simpan pointer-nya agar mudah memasukkan anak nanti
    NodeParent Kat1 = alokasiNodeParent("K01", "Makanan Berat");
    insertFirstParent(L, Kat1);

    NodeParent Kat2 = alokasiNodeParent("K02", "Minuman");
    insertAfterParent(L, Kat2, Kat1);

    NodeParent Kat3 = alokasiNodeParent("K03", "Dessert");
    insertLastParent(L, Kat3);

    cout << endl;

    // 3. Memasukkan Data Child (Menu Makanan) ke Kategori Tertentu

    // --> Isi Kategori Makanan Berat (K01)
    NodeChild Mkn1 = alokasiNodeChild("M01", "Nasi Goreng Spesial", 25000);
    insertFirstChild(Kat1->L_Anak, Mkn1);

    NodeChild Mkn2 = alokasiNodeChild("M02", "Ayam Bakar Madu", 30000);
    insertLastChild(Kat1->L_Anak, Mkn2);

    // --> Isi Kategori Minuman (K02)
    NodeChild Min1 = alokasiNodeChild("D01", "Es Teh Manis", 5000);
    insertLastChild(Kat2->L_Anak, Min1);

    NodeChild Min2 = alokasiNodeChild("D02", "Jus Alpukat", 15000);
    insertFirstChild(Kat2->L_Anak, Min2);

    // --> Isi Kategori Dessert (K03)
    NodeChild Des1 = alokasiNodeChild("S01", "Puding Coklat", 10000);
    insertLastChild(Kat3->L_Anak, Des1);
    cout << endl;

    cout << "=== TAMPILAN AWAL MENU ===" << endl;
    printStrukturMLL(L);
    cout << endl;

    // 4. Test Pencarian (Find)
    cout << "=== TEST PENCARIAN ===" << endl;
    findParentByID(L, "K02"); // Cari Kategori Minuman
    cout << "---------------------------" << endl;
    findChildByID(L, "M01"); // Cari Nasi Goreng
    cout << "---------------------------" << endl;
    findChildByID(L, "X99"); // Cari data ngawur (harus not found)
    cout << "---------------------------" << endl;
    cout << endl;

    // 5. Test Update Data
    cout << "=== TEST UPDATE ===" << endl;
    // Update Nama Kategori (Parent)
    // Mengubah "Dessert" menjadi "Makanan Penutup"
    updateDataParentByID(L, "K03", "Makanan Penutup");
    cout << "---------------------------" << endl;

    // Update Data Makanan (Child)
    // Mengubah "Nasi Goreng Spesial" jadi "Nasgor Gila", harga naik jadi 28000
    updateDataChildByID(L, "M01", "Nasgor Gila", 28000);
    cout << "---------------------------" << endl;

    cout << "\n=== SETELAH UPDATE ===" << endl;
    // Kita cek apakah data berubah
    printListInduk(L); // Cek nama kategori saja
    cout << endl;
    printListAnak(L, Kat1); // Cek list anak di kategori 1
    cout << endl;

    // 6. Test Penghapusan (Delete)
    cout << "=== TEST DELETE ===" << endl;

    // Hapus Child: Hapus Jus Alpukat (D02) dari Minuman
    cout << "> Menghapus Child D02..." << endl;
    deleteFirstChild(Kat2->L_Anak);

    // Hapus Parent: Hapus Kategori Dessert/Makanan Penutup (K03)
    // DeleteLastParent akan menghapus elemen terakhir (K03)
    cout << "> Menghapus Parent Terakhir (K03)..." << endl;
    deleteLastParent(L);

    cout << "\n=== TAMPILAN AKHIR MENU ===" << endl;
    printStrukturMLL(L);

    return 0;
}
```
Program utama menjalankan satu skenario menu restoran dari awal sampai akhir. Tiga kategori dibuat dengan insertFirst, insertAfter, dan insertLast. Setiap kategori lalu diisi menu: Makanan Berat dengan Nasi Goreng Spesial dan Ayam Bakar Madu, Minuman dengan Jus Alpukat (disisipkan di depan) dan Es Teh Manis, serta Dessert dengan Puding Coklat. Setelah struktur dicetak, program mencoba pencarian K02, M01, dan X99 (ID yang memang tidak ada), kemudian memperbarui K03 menjadi Makanan Penutup dan M01 menjadi Nasgor Gila seharga 28000. Pada tahap penghapusan, Jus Alpukat dan kategori terakhir K03 dihapus, sehingga struktur akhir hanya berisi kategori Makanan Berat dan Minuman.

## Unguided 

### 1. Perhatikan program 46 multilist.h, buat multilist.cpp untuk implementasi semua fungsi pada multilist.h. Buat main.cpp untuk pemanggilan fungsi-fungsi tersebut.

### multilist.h
```C++
#ifndef MULTILIST_H_INCLUDED
#define MULTILIST_H_INCLUDED

#include <iostream>
#define Nil NULL

using namespace std;

typedef bool boolean;
typedef int infotypeanak;
typedef int infotypeinduk;
typedef struct elemen_list_induk *address;
typedef struct elemen_list_anak *address_anak;

struct elemen_list_anak {
    infotypeanak info;
    address_anak next;
    address_anak prev;
};

struct listanak {
    address_anak first;
    address_anak last;
};

struct elemen_list_induk {
    infotypeinduk info;
    listanak lanak;
    address next;
    address prev;
};

struct listinduk {
    address first;
    address last;
};

boolean ListEmpty(listinduk L);
boolean ListEmptyAnak(listanak L);

void CreateList(listinduk &L);
void CreateListAnak(listanak &L);

address alokasi(infotypeinduk P);
address_anak alokasiAnak(infotypeanak P);
void dealokasi(address P);
void dealokasiAnak(address_anak P);

address findElm(listinduk L, infotypeinduk X);
address_anak findElm(listanak Lanak, infotypeanak X);
boolean fFindElm(listinduk L, address P);
boolean fFindElmanak(listanak Lanak, address_anak P);
address findBefore(listinduk L, address P);
address_anak findBeforeAnak(listanak Lanak, infotypeinduk X, address_anak P);

void insertFirst(listinduk &L, address P);
void insertAfter(listinduk &L, address P, address Prec);
void insertLast(listinduk &L, address P);

void insertFirstAnak(listanak &L, address_anak P);
void insertAfterAnak(listanak &L, address_anak P, address_anak Prec);
void insertLastAnak(listanak &L, address_anak P);

void delFirst(listinduk &L, address &P);
void delLast(listinduk &L, address &P);
void delAfter(listinduk &L, address &P, address Prec);
void delp(listinduk &L, infotypeinduk X);

void delFirstAnak(listanak &L, address_anak &P);
void delLastAnak(listanak &L, address_anak &P);
void delAfterAnak(listanak &L, address_anak &P, address_anak Prec);
void delPAnak(listanak &L, infotypeanak X);

void printInfo(listinduk L);
int nbList(listinduk L);
void printInfoAnak(listanak Lanak);
int nbListAnak(listanak Lanak);

void delAll(listinduk &L);

#endif
```

### multilist.cpp
```C++
#include "multilist.h"

boolean ListEmpty(listinduk L) {
    return (L.first == Nil && L.last == Nil);
}

boolean ListEmptyAnak(listanak L) {
    return (L.first == Nil && L.last == Nil);
}

void CreateList(listinduk &L) {
    L.first = Nil;
    L.last = Nil;
}

void CreateListAnak(listanak &L) {
    L.first = Nil;
    L.last = Nil;
}

address alokasi(infotypeinduk P) {
    address nodeBaru = new elemen_list_induk;
    nodeBaru->info = P;
    CreateListAnak(nodeBaru->lanak);
    nodeBaru->next = Nil;
    nodeBaru->prev = Nil;
    return nodeBaru;
}

address_anak alokasiAnak(infotypeanak P) {
    address_anak nodeBaru = new elemen_list_anak;
    nodeBaru->info = P;
    nodeBaru->next = Nil;
    nodeBaru->prev = Nil;
    return nodeBaru;
}

void dealokasi(address P) {
    if (P != Nil) {
        P->next = Nil;
        P->prev = Nil;
        delete P;
    }
}

void dealokasiAnak(address_anak P) {
    if (P != Nil) {
        P->next = Nil;
        P->prev = Nil;
        delete P;
    }
}

address findElm(listinduk L, infotypeinduk X) {
    address bantu = L.first;
    while (bantu != Nil) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->next;
    }
    return Nil;
}

address_anak findElm(listanak Lanak, infotypeanak X) {
    address_anak bantu = Lanak.first;
    while (bantu != Nil) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->next;
    }
    return Nil;
}

boolean fFindElm(listinduk L, address P) {
    address bantu = L.first;
    while (bantu != Nil) {
        if (bantu == P) {
            return true;
        }
        bantu = bantu->next;
    }
    return false;
}

boolean fFindElmanak(listanak Lanak, address_anak P) {
    address_anak bantu = Lanak.first;
    while (bantu != Nil) {
        if (bantu == P) {
            return true;
        }
        bantu = bantu->next;
    }
    return false;
}

address findBefore(listinduk L, address P) {
    if (P == Nil || P == L.first) {
        return Nil;
    }
    return P->prev;
}

address_anak findBeforeAnak(listanak Lanak, infotypeinduk X, address_anak P) {
    (void)X;
    if (P == Nil || P == Lanak.first) {
        return Nil;
    }
    return P->prev;
}

void insertFirst(listinduk &L, address P) {
    if (ListEmpty(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->next = L.first;
        L.first->prev = P;
        L.first = P;
    }
}

void insertAfter(listinduk &L, address P, address Prec) {
    if (Prec != Nil && P != Nil) {
        if (Prec == L.last) {
            insertLast(L, P);
        } else {
            P->next = Prec->next;
            P->prev = Prec;
            Prec->next->prev = P;
            Prec->next = P;
        }
    }
}

void insertLast(listinduk &L, address P) {
    if (ListEmpty(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->prev = L.last;
        L.last->next = P;
        L.last = P;
    }
}

void insertFirstAnak(listanak &L, address_anak P) {
    if (ListEmptyAnak(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->next = L.first;
        L.first->prev = P;
        L.first = P;
    }
}

void insertAfterAnak(listanak &L, address_anak P, address_anak Prec) {
    if (Prec != Nil && P != Nil) {
        if (Prec == L.last) {
            insertLastAnak(L, P);
        } else {
            P->next = Prec->next;
            P->prev = Prec;
            Prec->next->prev = P;
            Prec->next = P;
        }
    }
}

void insertLastAnak(listanak &L, address_anak P) {
    if (ListEmptyAnak(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->prev = L.last;
        L.last->next = P;
        L.last = P;
    }
}

void delFirst(listinduk &L, address &P) {
    if (!ListEmpty(L)) {
        P = L.first;
        if (L.first == L.last) {
            L.first = Nil;
            L.last = Nil;
        } else {
            L.first = L.first->next;
            L.first->prev = Nil;
            P->next = Nil;
        }
        address_anak anakHapus;
        while (!ListEmptyAnak(P->lanak)) {
            delFirstAnak(P->lanak, anakHapus);
            dealokasiAnak(anakHapus);
        }
    } else {
        P = Nil;
    }
}

void delLast(listinduk &L, address &P) {
    if (!ListEmpty(L)) {
        P = L.last;
        if (L.first == L.last) {
            L.first = Nil;
            L.last = Nil;
        } else {
            L.last = L.last->prev;
            L.last->next = Nil;
            P->prev = Nil;
        }
        address_anak anakHapus;
        while (!ListEmptyAnak(P->lanak)) {
            delFirstAnak(P->lanak, anakHapus);
            dealokasiAnak(anakHapus);
        }
    } else {
        P = Nil;
    }
}

void delAfter(listinduk &L, address &P, address Prec) {
    if (!ListEmpty(L) && Prec != Nil && Prec->next != Nil) {
        P = Prec->next;
        if (P == L.last) {
            delLast(L, P);
        } else {
            Prec->next = P->next;
            P->next->prev = Prec;
            P->next = Nil;
            P->prev = Nil;
            address_anak anakHapus;
            while (!ListEmptyAnak(P->lanak)) {
                delFirstAnak(P->lanak, anakHapus);
                dealokasiAnak(anakHapus);
            }
        }
    } else {
        P = Nil;
    }
}

void delp(listinduk &L, infotypeinduk X) {
    address target = findElm(L, X);
    address dihapus = Nil;
    if (target != Nil) {
        if (target == L.first) {
            delFirst(L, dihapus);
        } else if (target == L.last) {
            delLast(L, dihapus);
        } else {
            delAfter(L, dihapus, target->prev);
        }
        dealokasi(dihapus);
    }
}

void delFirstAnak(listanak &L, address_anak &P) {
    if (!ListEmptyAnak(L)) {
        P = L.first;
        if (L.first == L.last) {
            L.first = Nil;
            L.last = Nil;
        } else {
            L.first = L.first->next;
            L.first->prev = Nil;
            P->next = Nil;
        }
    } else {
        P = Nil;
    }
}

void delLastAnak(listanak &L, address_anak &P) {
    if (!ListEmptyAnak(L)) {
        P = L.last;
        if (L.first == L.last) {
            L.first = Nil;
            L.last = Nil;
        } else {
            L.last = L.last->prev;
            L.last->next = Nil;
            P->prev = Nil;
        }
    } else {
        P = Nil;
    }
}

void delAfterAnak(listanak &L, address_anak &P, address_anak Prec) {
    if (!ListEmptyAnak(L) && Prec != Nil && Prec->next != Nil) {
        P = Prec->next;
        if (P == L.last) {
            delLastAnak(L, P);
        } else {
            Prec->next = P->next;
            P->next->prev = Prec;
            P->next = Nil;
            P->prev = Nil;
        }
    } else {
        P = Nil;
    }
}

void delPAnak(listanak &L, infotypeanak X) {
    address_anak target = findElm(L, X);
    address_anak dihapus = Nil;
    if (target != Nil) {
        if (target == L.first) {
            delFirstAnak(L, dihapus);
        } else if (target == L.last) {
            delLastAnak(L, dihapus);
        } else {
            delAfterAnak(L, dihapus, target->prev);
        }
        dealokasiAnak(dihapus);
    }
}

void printInfo(listinduk L) {
    if (ListEmpty(L)) {
        cout << "List induk kosong." << endl;
        return;
    }
    address bantu = L.first;
    int i = 1;
    while (bantu != Nil) {
        cout << "Induk " << i << " [ID: " << bantu->info << "] -> ";
        printInfoAnak(bantu->lanak);
        bantu = bantu->next;
        i++;
    }
}

int nbList(listinduk L) {
    int jumlah = 0;
    address bantu = L.first;
    while (bantu != Nil) {
        jumlah++;
        bantu = bantu->next;
    }
    return jumlah;
}

void printInfoAnak(listanak Lanak) {
    if (ListEmptyAnak(Lanak)) {
        cout << "(tidak ada anak)" << endl;
        return;
    }
    address_anak bantu = Lanak.first;
    cout << "Anak: ";
    while (bantu != Nil) {
        cout << bantu->info;
        if (bantu->next != Nil) {
            cout << " <-> ";
        }
        bantu = bantu->next;
    }
    cout << endl;
}

int nbListAnak(listanak Lanak) {
    int jumlah = 0;
    address_anak bantu = Lanak.first;
    while (bantu != Nil) {
        jumlah++;
        bantu = bantu->next;
    }
    return jumlah;
}

void delAll(listinduk &L) {
    address dihapus = Nil;
    while (!ListEmpty(L)) {
        delFirst(L, dihapus);
        dealokasi(dihapus);
    }
}
```

### main.cpp
```C++
#include "multilist.h"

int main() {
    listinduk L;
    CreateList(L);

    cout << "=== 1. INSERT INDUK ===" << endl;
    address P1 = alokasi(101);
    address P2 = alokasi(102);
    address P3 = alokasi(103);
    address P4 = alokasi(104);

    insertFirst(L, P1);
    insertLast(L, P3);
    insertAfter(L, P2, P1);
    insertAfter(L, P4, P3);

    cout << "Jumlah list induk: " << nbList(L) << endl;
    printInfo(L);

    cout << "\n=== 2. INSERT ANAK ===" << endl;
    address_anak A1 = alokasiAnak(11);
    address_anak A2 = alokasiAnak(12);
    address_anak A3 = alokasiAnak(13);
    insertFirstAnak(P1->lanak, A1);
    insertLastAnak(P1->lanak, A3);
    insertAfterAnak(P1->lanak, A2, A1);

    address_anak B1 = alokasiAnak(21);
    address_anak B2 = alokasiAnak(22);
    insertFirstAnak(P2->lanak, B1);
    insertLastAnak(P2->lanak, B2);

    address_anak C1 = alokasiAnak(31);
    insertFirstAnak(P3->lanak, C1);

    printInfo(L);
    cout << "Jumlah anak induk 101: " << nbListAnak(P1->lanak) << endl;

    cout << "\n=== 3. PENCARIAN (FIND) ===" << endl;
    address cariInduk = findElm(L, 102);
    cout << "Cari induk 102: " << (cariInduk != Nil ? "Ditemukan" : "Tidak ditemukan") << endl;
    cout << "Cek alamat P2 ada di L: " << (fFindElm(L, P2) ? "Ya" : "Tidak") << endl;

    address_anak cariAnak = findElm(P1->lanak, 12);
    cout << "Cari anak 12 di induk 101: " << (cariAnak != Nil ? "Ditemukan" : "Tidak ditemukan") << endl;
    cout << "Cek alamat A2 ada di anak 101: " << (fFindElmanak(P1->lanak, A2) ? "Ya" : "Tidak") << endl;

    if (findBefore(L, P3) != Nil) {
        cout << "Elemen sebelum induk 103: " << findBefore(L, P3)->info << endl;
    }
    if (findBeforeAnak(P1->lanak, 101, A3) != Nil) {
        cout << "Elemen anak sebelum 13: " << findBeforeAnak(P1->lanak, 101, A3)->info << endl;
    }

    cout << "\n=== 4. DELETE ANAK & INDUK ===" << endl;
    delPAnak(P1->lanak, 12);
    address_anak anakTerhapus = Nil;
    delFirstAnak(P2->lanak, anakTerhapus);
    dealokasiAnak(anakTerhapus);
    delLastAnak(P2->lanak, anakTerhapus);
    dealokasiAnak(anakTerhapus);

    delp(L, 102);
    address indukTerhapus = Nil;
    delFirst(L, indukTerhapus);
    dealokasi(indukTerhapus);
    delLast(L, indukTerhapus);
    dealokasi(indukTerhapus);

    printInfo(L);
    cout << "Jumlah list induk tersisa: " << nbList(L) << endl;

    cout << "\n=== 5. HAPUS SEMUA (DELALL) ===" << endl;
    delAll(L);
    cout << "List induk kosong? " << (ListEmpty(L) ? "Ya" : "Tidak") << endl;
    printInfo(L);

    return 0;
}
```

### Output Unguided 1 :
![Screenshot Output Unguided 1](https://github.com/arvinihsnn/Praktikum-Struktur-Data-13/blob/main/Output-Unguided/Output-Unguided-1.png)

Soal pertama meminta implementasi multilist.h menjadi multilist.cpp lengkap dengan main.cpp pengujinya. Data induk dan anak berupa bilangan bulat, dan keduanya disusun sebagai *double linked list*. Seluruh fungsi di header dikerjakan di multilist.cpp, mencakup pembuatan dan alokasi, tiga pencarian (berdasarkan nilai, alamat, dan elemen sebelum), penyisipan dan penghapusan untuk dua tingkat, penghitungan jumlah elemen, pencetakan, serta delAll. Setiap penghapusan induk lebih dulu mengosongkan list anaknya. Di main.cpp, induk 101 sampai 104 disisipkan dengan tiga cara berbeda, diberi anak, dicari, lalu sebagian dihapus. Menurut alur kodenya, induk 102, 101, dan 104 terhapus sehingga hanya 103 yang tersisa, dan delAll akhirnya mengosongkan list.

### 2. Buatlah ADT Multi Linked list sebagai berikut di dalam file “circularlist.h”. Buatlah implementasi ADT Doubly Linked list pada file “circularlist.cpp”. Tambahkan  fungsi/prosedur berikut pada file “main.cpp”. 

### circularlist.h
```C++
#ifndef CIRCULARLIST_H_INCLUDED
#define CIRCULARLIST_H_INCLUDED

#include <iostream>
#include <string>

#define Nil NULL

using namespace std;

struct mahasiswa {
    string nama;
    string nim;
    char jenis_kelamin;
    float ipk;
};

typedef mahasiswa infotype;
typedef struct ElmList *address;

struct ElmList {
    infotype info;
    address next;
};

struct List {
    address First;
};

void CreateList(List &L);
void createList(List &L);
address alokasi(infotype x);
void dealokasi(address &P);
void insertFirst(List &L, address P);
void insertAfter(List &L, address Prec, address P);
void insertLast(List &L, address P);
void deleteFirst(List &L, address &P);
void deleteAfter(List &L, address Prec, address &P);
void deleteLast(List &L, address &P);
address findElm(List L, infotype x);
void printInfo(List L);

#endif
```

### circularlist.cpp
```C++
#include "circularlist.h"

void CreateList(List &L) {
    L.First = Nil;
}

void createList(List &L) {
    CreateList(L);
}

address alokasi(infotype x) {
    address P = new ElmList;
    if (P != Nil) {
        P->info = x;
        P->next = Nil;
    }
    return P;
}

void dealokasi(address &P) {
    if (P != Nil) {
        P->next = Nil;
        delete P;
        P = Nil;
    }
}

void insertFirst(List &L, address P) {
    if (P == Nil) return;

    if (L.First == Nil) {
        L.First = P;
        P->next = L.First;
    } else {
        address last = L.First;
        while (last->next != L.First) {
            last = last->next;
        }
        P->next = L.First;
        last->next = P;
        L.First = P;
    }
}

void insertAfter(List &L, address Prec, address P) {
    if (L.First == Nil || Prec == Nil || P == Nil) return;

    P->next = Prec->next;
    Prec->next = P;
}

void insertLast(List &L, address P) {
    if (P == Nil) return;

    if (L.First == Nil) {
        L.First = P;
        P->next = L.First;
    } else {
        address last = L.First;
        while (last->next != L.First) {
            last = last->next;
        }
        last->next = P;
        P->next = L.First;
    }
}

void deleteFirst(List &L, address &P) {
    if (L.First == Nil) {
        P = Nil;
        return;
    }

    P = L.First;
    if (P->next == L.First) {
        L.First = Nil;
        P->next = Nil;
    } else {
        address last = L.First;
        while (last->next != L.First) {
            last = last->next;
        }
        L.First = P->next;
        last->next = L.First;
        P->next = Nil;
    }
}

void deleteAfter(List &L, address Prec, address &P) {
    if (L.First == Nil || Prec == Nil || Prec->next == L.First) {
        P = Nil;
        return;
    }

    P = Prec->next;
    Prec->next = P->next;
    P->next = Nil;
}

void deleteLast(List &L, address &P) {
    if (L.First == Nil) {
        P = Nil;
        return;
    }

    if (L.First->next == L.First) {
        P = L.First;
        L.First = Nil;
        P->next = Nil;
    } else {
        address prev = Nil;
        address last = L.First;
        while (last->next != L.First) {
            prev = last;
            last = last->next;
        }
        P = last;
        prev->next = L.First;
        P->next = Nil;
    }
}

address findElm(List L, infotype x) {
    if (L.First == Nil) {
        return Nil;
    }

    address bantu = L.First;
    do {
        if (bantu->info.nim == x.nim) {
            return bantu;
        }
        bantu = bantu->next;
    } while (bantu != L.First);

    return Nil;
}

void printInfo(List L) {
    if (L.First == Nil) {
        return;
    }

    address bantu = L.First;
    do {
        cout << "Nama : " << bantu->info.nama << endl;
        cout << "NIM : " << bantu->info.nim << endl;
        cout << "L/P : " << bantu->info.jenis_kelamin << endl;
        cout << "IPK : " << bantu->info.ipk << endl;
        cout << endl;
        bantu = bantu->next;
    } while (bantu != L.First);
}
```

### main.cpp
```C++
#include "circularlist.h"

address createData(string nama, string nim, char jenis_kelamin, float ipk) {
    infotype x;
    address P;
    x.nama = nama;
    x.nim = nim;
    x.jenis_kelamin = jenis_kelamin;
    x.ipk = ipk;
    P = alokasi(x);
    return P;
}

int main() {
    List L, A, B, L2;
    address P1 = Nil;
    address P2 = Nil;
    infotype x;

    createList(L);

    cout << "coba insert first, last, dan after" << endl;
    P1 = createData("Danu", "04", 'l', 4.0);
    insertFirst(L, P1);

    P1 = createData("Fahmi", "06", 'l', 3.45);
    insertLast(L, P1);

    P1 = createData("Bobi", "02", 'l', 3.71);
    insertFirst(L, P1);

    P1 = createData("Ali", "01", 'l', 3.3);
    insertFirst(L, P1);

    P1 = createData("Gita", "07", 'p', 3.75);
    insertLast(L, P1);

    x.nim = "02";
    P1 = findElm(L, x);
    P2 = createData("Cindi", "03", 'p', 3.5);
    insertAfter(L, P1, P2);

    x.nim = "04";
    P1 = findElm(L, x);
    P2 = createData("Eli", "05", 'p', 3.4);
    insertAfter(L, P1, P2);

    x.nim = "07";
    P1 = findElm(L, x);
    P2 = createData("Hilmi", "08", 'l', 3.3);
    insertAfter(L, P1, P2);

    printInfo(L);
    return 0;
}
```

### Output Unguided 2 :
![Screenshot Output Unguided 2](https://github.com/arvinihsnn/Praktikum-Struktur-Data-13/blob/main/Output-Unguided/Output-Unguided-2.png)

Soal kedua beralih ke *circular linked list* untuk menyimpan data mahasiswa berisi nama, NIM, jenis kelamin, dan IPK. List hanya memiliki penunjuk First, dan elemen terakhir menyambung kembali ke elemen pertama. Karena tidak ada NULL, findElm dan printInfo memakai perulangan do-while yang berhenti saat kembali ke First, dan fungsi di ujung list (insertFirst, insertLast, deleteFirst, deleteLast) harus menelusuri sampai elemen terakhir untuk menjaga sambungan melingkar. Pada main.cpp, data dibuat lewat createData lalu disisipkan dengan campuran insertFirst, insertLast, dan insertAfter. Menurut alur kodenya, hasil cetaknya delapan mahasiswa yang berurutan menurut NIM, dari 01 (Ali) sampai 08 (Hilmi).

## Kesimpulan
Dari Modul 13 ini saya melihat bahwa *linked list* bisa dikembangkan sesuai kebutuhan data. *Multi linked list* cocok untuk data satu-ke-banyak, seperti kategori dan menu atau induk dan anak, karena tiap induk membawa daftar anaknya sendiri. *Circular linked list* cocok untuk daftar yang penelusurannya berputar, dengan syarat perulangan dihentikan saat kembali ke elemen awal dan bukan menunggu NULL. Hal yang paling sering menentukan benar tidaknya program adalah pengaturan *pointer* pada kasus khusus, yaitu list kosong, satu elemen, dan operasi di ujung list. Saya juga belajar bahwa urutan penghapusan itu penting: anak dibebaskan dulu, baru induknya, agar tidak ada memori yang terbuang.

## Referensi
[1] Annisa. (n.d.). Pengertian Linked List: Struktur Data dalam Pemrograman. Fakultas Ilmu Komputer dan Teknologi Informasi Medan: Universitas Muhammadiyah Sumatera Utara. Diakses pada 10 Desember 2026 melalui https://fikti.umsu.ac.id/pengertian-linked-list-struktur-data-dalam-pemrograman/.
