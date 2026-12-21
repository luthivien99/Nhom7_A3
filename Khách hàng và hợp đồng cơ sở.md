
Chủ đề 17: Bảo hiểm (mô phỏng): tính phí và bồi thường 
* Mô tả bài toán: Công ty bảo hiểm giả định bán bảo hiểm nhân thọ, sức khỏe, sức khỏe cao cấp và xe cơ giới. Phí được tính từ hồ sơ rủi 
*ro theo công thức chọn được: theo tuổi, theo mức rủi ro nghề nghiệp, hoặc theo thời hạn. Khi xảy ra sự kiện, khách nộp yêu cầu bồi thường; 
*hệ thống kiểm tra điều kiện (hợp đồng còn hiệu lực, loại sự kiện được bảo hiểm) rồi tính số tiền bồi thường tối đa theo hạn mức. 
*Yêu cầu khai báo lớp: - - 
- HopDongBaoHiem (TT) → BaoHiemNhanTho → BaoHiemSucKhoe → BaoHiemSucKhoeCaoCap; nhánh BaoHiemXeCoGioi. 
- CongThucPhi (TT) (Strategy); YeuCauBoiThuong, KhachHang, CongTyBaoHiem, HopDongFactory.
- Kế thừa và đa hình: tinhPhi(), mucBoiThuongToiDa(), kiemTraDieuKien(...) ảo. 
* Chương trình phải có menu dạng lặp lại cho đến khi người dùng chọn thoát:
- Hiển thị danh sách đánh số, người dùng nhập số để chọn; có mục 0. Thoát. - - - 
- Kiểm tra dữ liệu nhập: nhập chữ vào chỗ số, nhập ngoài phạm vi, nhập rỗng đều không làm chương trình dừng hoặc lặp vô hạn  (dùng cin.fail(), cin.clear(), cin.ignore() hoặc đọc dòng bằng getline rồi chuyển đổi). 
- Mỗi lựa chọn được tách thành một hàm riêng; không viết toàn bộ logic trong main. 
- Lỗi nghiệp vụ được báo bằng thông điệp rõ ràng; chương trình quay lại menu. 
* Menu chức năng: Lập hợp đồng; Chọn công thức tính phí; Nộp yêu cầu bồi thường; Xét duyệt; Tra cứu hợp đồng; Thống kê phí thu, tiền 
chi. 
* Lưu ý: Đây là mô phỏng học tập, không phải tư vấn bảo hiểm. Mọi hệ số do nhóm tự đặt và ghi rõ trong tài liệu.

Nội dung của thành viên 1: Khách hàng và hợp đồng cơ sở
Công việc cụ thể: Phân tích thông tin khách hàng, hợp đồng; xây dựng KhachHang và HopDongBaoHiem; khai báo thuộc tính chung, hàm thuần ảo; lập hợp đồng; kiểm tra dữ liệu và mã trùng.

'''cppp
#include <iostream>
#include <string>
#include <vector>
#include <sstream>
#include <iomanip>
#include <cctype>

using namespace std;


// 1. LOP KHACH HANG

class KhachHang {
private:
    string maKH;
    string hoTen;
    string soDienThoai;
    string diaChi;
    int tuoi;
    string ngheNghiep;

public:
    KhachHang(string ma, string ten, string sdt,
              string dc, int t, string nn) {
        maKH = ma;
        hoTen = ten;
        soDienThoai = sdt;
        diaChi = dc;
        tuoi = t;
        ngheNghiep = nn; 
    }

    string getMaKH() const {
        return maKH;
    }

    string getHoTen() const {
        return hoTen;
    }

    int getTuoi() const {
        return tuoi;
    }
	string getsoDienThoai() const {
    return soDienThoai;
	}
	
	string getdiaChi() const {
	    return diaChi;
	}
	
	string getNgheNghiep() const {
        return ngheNghiep;
	}
	
    bool hopLe() const {
        if (maKH.empty() || hoTen.empty() ||
            soDienThoai.empty() || diaChi.empty())
            return false;

        if (tuoi < 18 || tuoi > 100)
            return false;

        // So dien thoai phai co dung 10 chu so
		if (soDienThoai.length() != 10) {
		    return false;
		}
		
		// So dien thoai phai bat dau bang so 0
		if (soDienThoai[0] != '0') {
		    return false;
		}

		// Kiem tra tat ca ky tu deu la chu so
		int i;
		for (i = 0; i < 10; i++) {
		    if (!isdigit((unsigned char)soDienThoai[i])) {
		        return false;
		    }
		}


        return true;
    }

    void hienThi() const {
        cout << "\nMa khach hang: " << maKH;
        cout << "\nHo ten: " << hoTen;
        cout << "\nSo dien thoai: " << soDienThoai;
        cout << "\nDia chi: " << diaChi;
        cout << "\nTuoi: " << tuoi ;
        cout << "\nNghe Nghiep: " << ngheNghiep << endl;
        
    }
};


// 2. LOP HOP DONG BAO HIEM TRUU TUONG

class HopDongBaoHiem {
protected:
    string maHopDong;
    string maKhachHang;
    string ngayBatDau;
    string ngayKetThuc;

    double soTienBaoHiem;
    double phiBaoHiem;
    double hanMucBoiThuong;

    bool trangThai;

public:
    HopDongBaoHiem(string maHD, string maKH,
                   string ngayBD, string ngayKT,
                   double soTien, double hanMuc) {

        maHopDong = maHD;
        maKhachHang = maKH;
        ngayBatDau = ngayBD;
        ngayKetThuc = ngayKT;
        soTienBaoHiem = soTien;
        hanMucBoiThuong = hanMuc;

        phiBaoHiem = 0;
        trangThai = true;
    }

    virtual ~HopDongBaoHiem() {
    }

    string getMaHopDong() const {
        return maHopDong;
    }

    string getMaKhachHang() const {
        return maKhachHang;
    }

    double getPhiBaoHiem() const {
        return phiBaoHiem;
    }
	
	
	string getNgayBatDau() const {
	    return ngayBatDau;
	}
	
	string getNgayKetThuc() const {
	    return ngayKetThuc;
	}
	
	double getSoTienBaoHiem() const {
	    return soTienBaoHiem;
	}
	
	double getHanMucBoiThuong() const {
	    return hanMucBoiThuong;
	}
	
	bool getTrangThai() const {
	    return trangThai;
	}

    // Kiem tra ngay YYYY-MM-DD
    bool kiemTraNgay(string ngay) const {
        if (ngay.length() != 10)
            return false;

        if (ngay[4] != '-' || ngay[7] != '-')
            return false;

        int i;
        for (i = 0; i < 10; i++) {
            if (i != 4 && i != 7) {
                if (!isdigit((unsigned char)ngay[i]))
                    return false;
            }
        }

        int nam, thang, ngayTrongThang;

        nam = (ngay[0] - '0') * 1000
		    + (ngay[1] - '0') * 100
		    + (ngay[2] - '0') * 10
		    + (ngay[3] - '0');

        thang = (ngay[5] - '0') * 10
            + (ngay[6] - '0');

        ngayTrongThang = (ngay[8] - '0') * 10
            + (ngay[9] - '0');

        if (nam < 1900 || thang < 1 || thang > 12)
            return false;

        int soNgay[12] = {
            31, 28, 31, 30, 31, 30,
            31, 31, 30, 31, 30, 31
        };

        // Kiem tra nam nhuan
        if ((nam % 400 == 0) ||
            (nam % 4 == 0 && nam % 100 != 0)) {
            soNgay[1] = 29;
        }

        if (ngayTrongThang < 1 ||
            ngayTrongThang > soNgay[thang - 1])
            return false;

        return true;
    }

    // Kiem tra du lieu hop dong
    bool hopLe() const {
        if (maHopDong.empty() || maKhachHang.empty())
            return false;

        if (!kiemTraNgay(ngayBatDau) ||
            !kiemTraNgay(ngayKetThuc))
            return false;

        if (ngayKetThuc < ngayBatDau)
            return false;

        if (soTienBaoHiem <= 0 ||
            hanMucBoiThuong <= 0)
            return false;

        return true;
    }

    // Kiem tra hop dong con hieu luc
    bool conHieuLuc(string ngayYeuCau) const {
        if (!trangThai)
            return false;

        if (!kiemTraNgay(ngayYeuCau))
            return false;

        if (ngayYeuCau < ngayBatDau ||
            ngayYeuCau > ngayKetThuc)
            return false;

        return true;
    }

    void huyHopDong() {
        trangThai = false;
    }

    // Ba phuong thuc ao thuan tuy
    virtual double tinhPhi() = 0;

    virtual double mucBoiThuongToiDa() const = 0;

    virtual bool kiemTraDieuKien(
        string suKien, string ngayYeuCau) const = 0;

    virtual void hienThi() const {
        cout << "\nMa hop dong: " << maHopDong;
        cout << "\nMa khach hang: " << maKhachHang;
        cout << "\nNgay bat dau: " << ngayBatDau;
        cout << "\nNgay ket thuc: " << ngayKetThuc;

        cout << "\nSo tien bao hiem: "
             << fixed << setprecision(0)
             << soTienBaoHiem;

        cout << "\nPhi bao hiem: "
             << phiBaoHiem;

        cout << "\nHan muc boi thuong: "
             << hanMucBoiThuong;

        cout << "\nTrang thai: "
             << (trangThai ? "Dang hoat dong" : "Da huy")
             << endl;
    }
};


// 3. LOP BAO HIEM NHAN THO MINH HOA

class BaoHiemNhanTho : public HopDongBaoHiem {
public:
    BaoHiemNhanTho(string maHD, string maKH,
                   string ngayBD, string ngayKT,
                   double soTien, double hanMuc)
        : HopDongBaoHiem(maHD, maKH, ngayBD,
                         ngayKT, soTien, hanMuc) {
    }

    double tinhPhi() {
        phiBaoHiem = soTienBaoHiem * 0.02;
        return phiBaoHiem;
    }

    double mucBoiThuongToiDa() const {
        if (soTienBaoHiem < hanMucBoiThuong)
            return soTienBaoHiem;

        return hanMucBoiThuong;
    }

    bool kiemTraDieuKien(
        string suKien, string ngayYeuCau) const {

        if (!conHieuLuc(ngayYeuCau))
            return false;

        if (suKien == "Tu vong")
            return true;

        return false;
    }
};


// 4. LOP QUAN LY HOP DONG

class QuanLyHopDong {
private:
    vector<KhachHang> danhSachKhachHang;
    vector<HopDongBaoHiem*> danhSachHopDong;

public:
    ~QuanLyHopDong() {
        int i;
        for (i = 0; i < (int)danhSachHopDong.size(); i++) {
            delete danhSachHopDong[i];
        }
    }

    bool trungMaKhachHang(string ma) const {
        int i;

        for (i = 0; i < (int)danhSachKhachHang.size(); i++) {
            if (danhSachKhachHang[i].getMaKH() == ma)
                return true;
        }

        return false;
    }

    bool trungMaHopDong(string ma) const {
        int i;

        for (i = 0; i < (int)danhSachHopDong.size(); i++) {
            if (danhSachHopDong[i]->getMaHopDong() == ma)
                return true;
        }

        return false;
    }

    bool tonTaiKhachHang(string ma) const {
        return trungMaKhachHang(ma);
    }

    bool themKhachHang(KhachHang kh) {
        if (!kh.hopLe()) {
            cout << "\nThong tin khach hang khong hop le!";
            return false;
        }

        if (trungMaKhachHang(kh.getMaKH())) {
            cout << "\nMa khach hang da ton tai!";
            return false;
        }

        danhSachKhachHang.push_back(kh);

        cout << "\nThem khach hang thanh cong!";
        return true;
    }

    bool lapHopDong(HopDongBaoHiem* hd) {
        if (hd == NULL) {
            cout << "\nHop dong khong hop le!";
            return false;
        }

        if (!hd->hopLe()) {
            cout << "\nThong tin hop dong khong hop le!";
            delete hd;
            return false;
        }

        if (trungMaHopDong(hd->getMaHopDong())) {
            cout << "\nMa hop dong da ton tai!";
            delete hd;
            return false;
        }

        if (!tonTaiKhachHang(hd->getMaKhachHang())) {
            cout << "\nKhach hang chua ton tai!";
            delete hd;
            return false;
        }

        hd->tinhPhi();

        danhSachHopDong.push_back(hd);

        cout << "\nLap hop dong thanh cong!";
        return true;
    }

    
void hienThiKhachHang() const {
    if (danhSachKhachHang.empty()) {
        cout << "\nChua co khach hang!";
        return;
    }

    cout << "\n";
    cout << "===========================================================================================\n";
    cout << "| STT | Ma KH  | Ho ten              | So dien thoai | Dia chi       |  Nghe nghiep | Tuoi |\n";
    cout << "===========================================================================================\n";

    for (int i = 0; i < (int)danhSachKhachHang.size(); i++) {
        cout << "| "
             << left << setw(3) << i + 1 << " | "
             << setw(6) << danhSachKhachHang[i].getMaKH() << " | "
             << setw(19) << danhSachKhachHang[i].getHoTen() << " | "
             << setw(13) << danhSachKhachHang[i].getsoDienThoai() << " | "
             << setw(13) << danhSachKhachHang[i].getdiaChi() << " | "
             << setw(4) << danhSachKhachHang[i].getTuoi() <<" | "
             << setw(10) << danhSachKhachHang[i].getNgheNghiep()<< " |\n";
    }

    cout << "==========================================================================\n";
}


   
void hienThiHopDong() const {
    if (danhSachHopDong.empty()) {
        cout << "\nChua co hop dong!";
        return;
    }

    cout << "\n";
    cout << "============================================================================================================\n";

    cout << "| STT | Ma HD  | Ma KH  | Ngay bat dau | Ngay ket thuc | So tien BH | Phi bao hiem | Han muc BT | Trang thai |\n";

    cout << "============================================================================================================\n";

    for (int i = 0; i < (int)danhSachHopDong.size(); i++) {

        cout << "| "
             << left << setw(3) << i + 1 << " | "
             << setw(6) << danhSachHopDong[i]->getMaHopDong() << " | "
             << setw(6) << danhSachHopDong[i]->getMaKhachHang() << " | "
             << setw(12) << danhSachHopDong[i]->getNgayBatDau() << " | "
             << setw(12) << danhSachHopDong[i]->getNgayKetThuc() << " | "
             << right << setw(10) << fixed << setprecision(0)
             << danhSachHopDong[i]->getSoTienBaoHiem() << " | "
             << setw(12) << danhSachHopDong[i]->getPhiBaoHiem() << " | "
             << setw(10) << danhSachHopDong[i]->getHanMucBoiThuong() << " | "
             << left << setw(10)
             << (danhSachHopDong[i]->getTrangThai()
                 ? "Hoat dong" : "Da huy")
             << " |\n";
    }

    cout << "============================================================================================================\n";
}

};


// 5. CAC HAM NHAP DU LIEU

string nhapChuoi(string thongBao) {
    string s;

    do {
        cout << thongBao;
        getline(cin, s);

        if (s.empty())
            cout << "Khong duoc de trong!\n";

    } while (s.empty());

    return s;
}
//Nhap so dien thoai 
string nhapSoDienThoai() {
    string sdt;
    int i;
    bool hopLe;

    while (true) {
        cout << "Nhap so dien thoai (10 so, bat dau bang 0): ";
        getline(cin, sdt);
        // Loai bo dau cach o dau chuoi
	while (!sdt.empty() && sdt[0] == ' ') {
	    sdt.erase(0, 1);
	}

        hopLe = true;

        if (sdt.length() != 10) {
            hopLe = false;
        }
        else if (sdt[0] != '0') {
            hopLe = false;
        }
        else {
            for (i = 0; i < 10; i++) {
                if (!isdigit((unsigned char)sdt[i])) {
                    hopLe = false;
                    break;
                }
            }
        }

        if (hopLe) {
            return sdt;
        }

        cout << "So dien thoai khong hop le!\n";
        cout << "Yeu cau: Bat dau bang so 0 va co dung 10 chu so.\n";
    }
}

int nhapSoNguyen(string thongBao, int minVal, int maxVal) {
    string dong;
    int n;
    char kyTuThua;

    while (true) {
        cout << thongBao;
        getline(cin, dong);

        stringstream ss(dong);

        if (!(ss >> n) || (ss >> kyTuThua)) {
            cout << "Du lieu khong hop le! Nhap lai.\n";
            continue;
        }

        if (n < minVal || n > maxVal) {
            cout << "Gia tri ngoai pham vi! Nhap lai.\n";
            continue;
        }

        return n;
    }
}

double nhapSoThuc(string thongBao) {
    string dong;
    double n;
    char kyTuThua;

    while (true) {
        cout << thongBao;
        getline(cin, dong);

        stringstream ss(dong);

        if (!(ss >> n) || (ss >> kyTuThua)) {
            cout << "Du lieu khong hop le! Nhap lai.\n";
            continue;
        }

        if (n <= 0) {
            cout << "So tien phai lon hon 0!\n";
            continue;
        }

        return n;
    }
}


// 6. CHUC NANG THEM KHACH HANG

void chucNangThemKhachHang(QuanLyHopDong &ql) {
    cout << "\n===== THEM NHIEU KHACH HANG =====\n";

    int soLuong = nhapSoNguyen(
        "Nhap so luong khach hang can them: ", 1, 1000);

    for (int i = 0; i < soLuong; i++) {
        cout << "\n========== KHACH HANG THU "
             << i + 1 << " ==========\n";

        string ma;

        // Kiem tra ma khach hang khong duoc trung
        while (true) {
            ma = nhapChuoi("Nhap ma khach hang: ");

            if (ql.trungMaKhachHang(ma)) {
                cout << "\nMa khach hang da ton tai!";
                cout << "\nVui long nhap ma khac!\n";
            }
            else {
                break;
            }
        }

        string ten = nhapChuoi("Nhap ho ten: ");
        string sdt = nhapSoDienThoai();
        string dc = nhapChuoi("Nhap dia chi: ");
        string ngheNghiep = nhapChuoi("Nhap nghe nghiep: ");

        int tuoi = nhapSoNguyen(
            "Nhap tuoi (18-100): ", 18, 100);

        KhachHang kh(ma, ten, sdt, dc, tuoi, ngheNghiep);

        ql.themKhachHang(kh);
    }
}

// 7. CHUC NANG LAP HOP DONG

void chucNangLapHopDong(QuanLyHopDong &ql) {
    cout << "\n===== LAP HOP DONG =====\n";

    string maHD = nhapChuoi("Nhap ma hop dong: ");
    string maKH = nhapChuoi("Nhap ma khach hang: ");
    

    string ngayBD = nhapChuoi(
        "Nhap ngay bat dau (YYYY-MM-DD): ");

    string ngayKT = nhapChuoi(
        "Nhap ngay ket thuc (YYYY-MM-DD): ");

    double soTien = nhapSoThuc(
        "Nhap so tien bao hiem: ");

    double hanMuc = nhapSoThuc(
        "Nhap han muc boi thuong: ");

    HopDongBaoHiem *hd = new BaoHiemNhanTho(
        maHD, maKH, ngayBD, ngayKT, soTien, hanMuc
    );

    ql.lapHopDong(hd);
}


// 8. HAM MAIN

int main() {
    QuanLyHopDong ql;
    int luaChon;

    do {
        cout << "\n================================";
        cout << "\n       QUAN LY BAO HIEM";
        cout << "\n================================";
        cout << "\n1. Them khach hang";
        cout << "\n2. Lap hop dong bao hiem";
        cout << "\n3. Hien thi danh sach khach hang";
        cout << "\n4. Hien thi danh sach hop dong";
        cout << "\n0. Thoat";
        cout << "\n================================";

        luaChon = nhapSoNguyen("\nNhap lua chon: ", 0, 4);

        switch (luaChon) {
        case 1:
            chucNangThemKhachHang(ql);
            break;

        case 2:
            chucNangLapHopDong(ql);
            break;

        case 3:
            ql.hienThiKhachHang();
            break;

        case 4:
            ql.hienThiHopDong();
            break;

        case 0:
            cout << "\nKet thuc chuong trinh!";
            break;
        }

    } while (luaChon != 0);

    return 0;
}
'''
