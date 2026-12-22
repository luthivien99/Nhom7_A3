#include "KieuDuLieu.h"
#include "NhapLieu.h"
#include "KhachHang.h"
#include "HopDongBaoHiem.h"
#include "CongThucPhi.h"
#include "YeuCauBoiThuong.h"

#include <algorithm>
#include <iostream>
#include <iomanip>
#include <memory>
#include <string>

using namespace std;

//======================================================
// LOP BAO HIEM NHAN THO
// Ke thua truc tiep tu HopDongBaoHiem
//======================================================

class BaoHiemNhanTho : public HopDongBaoHiem {
private:
    string nguoiThuHuong;

public:
    BaoHiemNhanTho();

    void nhap() override;
    double tinhPhi() const override;
    double mucBoiThuongToiDa() const override;
    bool kiemTraDieuKien(const YeuCauBoiThuong& yc) const override;
    void xuat() const override;
};

// Ham tao mac dinh
BaoHiemNhanTho::BaoHiemNhanTho()
    : HopDongBaoHiem() {
    nguoiThuHuong = "";
}

// Nhap thong tin hop dong chung va nguoi thu huong
void BaoHiemNhanTho::nhap() {
    HopDongBaoHiem::nhap();
    nguoiThuHuong = nhapChuoi("Nhap ten nguoi thu huong: ");
}

// Phi co so = 2% so tien bao hiem, sau do ap dung Strategy
double BaoHiemNhanTho::tinhPhi() const {
    const double TY_LE_PHI_CO_SO = 0.02;
    double phiCoSo = soTienBaoHiem * TY_LE_PHI_CO_SO;

    if (congThucPhi == nullptr) {
        return phiCoSo;
    }

    return congThucPhi->tinhPhi(phiCoSo, khachHang, thoiHan);
}

// Muc boi thuong toi da cua bao hiem nhan tho
double BaoHiemNhanTho::mucBoiThuongToiDa() const {
    return soTienBaoHiem;
}

// Chi chap nhan su kien tu vong
bool BaoHiemNhanTho::kiemTraDieuKien(const YeuCauBoiThuong& yc) const {
    return yc.getLoaiSuKien() == LoaiSuKien::TuVong;
}

// Xuat thong tin hop dong va thong tin rieng
void BaoHiemNhanTho::xuat() const {
    HopDongBaoHiem::xuat();
    cout << "Nguoi thu huong: " << nguoiThuHuong << '\n';
    cout << "Su kien duoc bao hiem: Tu vong\n";
}

//======================================================
// LOP BAO HIEM SUC KHOE
// Ke thua tu BaoHiemNhanTho theo cay ke thua da thong nhat
//======================================================

class BaoHiemSucKhoe : public BaoHiemNhanTho {
private:
    double hanMucDieuTri;

public:
    BaoHiemSucKhoe();

    void nhap() override;
    double tinhPhi() const override;
    double mucBoiThuongToiDa() const override;
    bool kiemTraDieuKien(const YeuCauBoiThuong& yc) const override;
    void xuat() const override;
};

BaoHiemSucKhoe::BaoHiemSucKhoe()
    : BaoHiemNhanTho() {
    hanMucDieuTri = 0;
}

void BaoHiemSucKhoe::nhap() {
    HopDongBaoHiem::nhap();
    hanMucDieuTri = nhapSoTien(
        "Nhap han muc dieu tri (VND): "
    );
}

double BaoHiemSucKhoe::tinhPhi() const {
    const double TY_LE_PHI_CO_SO = 0.03;
    double phiCoSo = soTienBaoHiem * TY_LE_PHI_CO_SO;

    if (congThucPhi == nullptr) {
        return phiCoSo;
    }

    return congThucPhi->tinhPhi(phiCoSo, khachHang, thoiHan);
}

double BaoHiemSucKhoe::mucBoiThuongToiDa() const {
    return min(soTienBaoHiem, hanMucDieuTri);
}

bool BaoHiemSucKhoe::kiemTraDieuKien(const YeuCauBoiThuong& yc) const {
    LoaiSuKien suKien = yc.getLoaiSuKien();

    return suKien == LoaiSuKien::NhapVien ||
           suKien == LoaiSuKien::DieuTri ||
           suKien == LoaiSuKien::PhauThuat;
}

void BaoHiemSucKhoe::xuat() const {
    HopDongBaoHiem::xuat();
    cout << "Han muc dieu tri: ";
    cout << fixed << setprecision(0) << hanMucDieuTri << " VND\n";
    cout << "Su kien duoc bao hiem: Nhap vien, dieu tri, phau thuat\n";
}

//======================================================
// LOP BAO HIEM SUC KHOE CAO CAP
// Ke thua tu BaoHiemSucKhoe
//======================================================

class BaoHiemSucKhoeCaoCap : public BaoHiemSucKhoe {
private:
    double hanMucBoSung;

public:
    BaoHiemSucKhoeCaoCap();

    void nhap() override;
    double tinhPhi() const override;
    double mucBoiThuongToiDa() const override;
    bool kiemTraDieuKien(const YeuCauBoiThuong& yc) const override;
    void xuat() const override;
};

BaoHiemSucKhoeCaoCap::BaoHiemSucKhoeCaoCap()
    : BaoHiemSucKhoe() {
    hanMucBoSung = 0;
}

void BaoHiemSucKhoeCaoCap::nhap() {
    // Nhap thong tin chung va han muc dieu tri co ban.
    BaoHiemSucKhoe::nhap();

    hanMucBoSung = nhapSoTien(
        "Nhap han muc bo sung (VND): "
    );
}

double BaoHiemSucKhoeCaoCap::tinhPhi() const {
    const double TY_LE_PHI_CO_SO = 0.05;
    double phiCoSo = soTienBaoHiem * TY_LE_PHI_CO_SO;

    if (congThucPhi == nullptr) {
        return phiCoSo;
    }

    return congThucPhi->tinhPhi(phiCoSo, khachHang, thoiHan);
}

double BaoHiemSucKhoeCaoCap::mucBoiThuongToiDa() const {
    return min(soTienBaoHiem,
               BaoHiemSucKhoe::mucBoiThuongToiDa() + hanMucBoSung);
}

bool BaoHiemSucKhoeCaoCap::kiemTraDieuKien(
    const YeuCauBoiThuong& yc
) const {
    // Theo enum hien tai, goi cao cap bao gom cac su kien suc khoe co ban.
    // Cac quyen loi ngoai tru/rang/kham dinh ky can bo sung LoaiSuKien
    // trong KieuDuLieu.h neu nhom muon kiem tra rieng.
    return BaoHiemSucKhoe::kiemTraDieuKien(yc);
}

void BaoHiemSucKhoeCaoCap::xuat() const {
    HopDongBaoHiem::xuat();
    cout << "Han muc bo sung: ";
    cout << fixed << setprecision(0) << hanMucBoSung << " VND\n";
    cout << "Muc boi thuong toi da (gom bo sung): ";
    cout << fixed << setprecision(0) << mucBoiThuongToiDa() << " VND\n";
    cout << "Quyen loi co ban: Nhap vien, dieu tri, phau thuat\n";
    cout << "Quyen loi mo rong du kien: Ngoai tru, nha khoa, kham dinh ky\n";
}

//======================================================
// LOP BAO HIEM XE CO GIOI
// Ke thua truc tiep tu HopDongBaoHiem
//======================================================

class BaoHiemXeCoGioi : public HopDongBaoHiem {
private:
    string bienSoXe;
    double giaTriXe;

public:
    BaoHiemXeCoGioi();

    void nhap() override;
    double tinhPhi() const override;
    double mucBoiThuongToiDa() const override;
    bool kiemTraDieuKien(const YeuCauBoiThuong& yc) const override;
    void xuat() const override;
};

BaoHiemXeCoGioi::BaoHiemXeCoGioi()
    : HopDongBaoHiem() {
    bienSoXe = "";
    giaTriXe = 0;
}

void BaoHiemXeCoGioi::nhap() {
    HopDongBaoHiem::nhap();

    bienSoXe = nhapChuoi("Nhap bien so xe: ");
    giaTriXe = nhapSoTien("Nhap gia tri xe (VND): ");
}

double BaoHiemXeCoGioi::tinhPhi() const {
    const double TY_LE_PHI_CO_SO = 0.015;
    double phiCoSo = soTienBaoHiem * TY_LE_PHI_CO_SO;

    if (congThucPhi == nullptr) {
        return phiCoSo;
    }

    return congThucPhi->tinhPhi(phiCoSo, khachHang, thoiHan);
}

double BaoHiemXeCoGioi::mucBoiThuongToiDa() const {
    return min(soTienBaoHiem, giaTriXe);
}

bool BaoHiemXeCoGioi::kiemTraDieuKien(
    const YeuCauBoiThuong& yc
) const {
    LoaiSuKien suKien = yc.getLoaiSuKien();

    return suKien == LoaiSuKien::VaCham ||
           suKien == LoaiSuKien::HuHongXe;
}

void BaoHiemXeCoGioi::xuat() const {
    HopDongBaoHiem::xuat();
    cout << "Bien so xe: " << bienSoXe << '\n';
    cout << "Gia tri xe: ";
    cout << fixed << setprecision(0) << giaTriXe << " VND\n";
    cout << "Su kien duoc bao hiem theo enum hien tai: Va cham, hu hong xe\n";
}
