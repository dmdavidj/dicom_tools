RD Reevaluation Tool

English | 한국어

English

A small portable tool that creates a re-evaluation RTDOSE (RD) from an existing DICOM RD file (e.g. exported from MIM) by subtracting a user-defined dose from every voxel.

new dose = max(original dose − subtracted dose, 0)

Example: subtracting 30 Gy turns 50 Gy into 20 Gy, and 20 Gy into 0 Gy.

Features
Subtract a dose in Gy or cGy from the whole dose grid; values below 0 are set to 0
Prefixes the Series Description with Reevaluation_ (e.g. MIM Sum Dose → Reevaluation_MIM Sum Dose)
Keeps all other information identical to the original: patient data, Study Instance UID, Frame of Reference UID, grid position and spacing, DoseGridScaling, referenced RT Plan, and so on
Batch processing of multiple RD files or whole folders
Shows the original and new maximum dose for each file
Never modifies the original file; writes Reevaluation_<original name>.dcm to the output folder
GUI (double-click) and command-line modes
What changes besides the dose
Item	Behavior	Reason
SOP Instance UID / Series Instance UID	Newly generated	If identical, MIM treats the file as the same object and may ignore or overwrite it. The new RD appears as a separate series under the same patient and study.
Stored DVH (DVHSequence)	Removed by default	It no longer matches the modified dose. MIM recalculates DVHs. Can be kept with an option.
Subtraction vs. scaling

This tool subtracts a constant dose; it does not scale (multiply) the dose. With scaling, the shape of the dose distribution is preserved. With subtraction, every region below the subtracted value becomes 0, and the shape of the remaining high-dose region changes.

Original	Scale ×0.4	Subtract 30 Gy
50 Gy	20 Gy	20 Gy
30 Gy	12 Gy	0 Gy
20 Gy	8 Gy	0 Gy

Note: Subtracting physical dose (Gy) between courses with different fractionation is not radiobiologically equivalent. Consider EQD2 conversion when that matters.

Usage
GUI
Run RD_Reevaluation.exe
Add RD files with 파일 추가 (Add files) or a folder with 폴더 추가 (Add folder)
Enter the dose to subtract and choose the unit (Gy / cGy)
Check the output folder and click 재평가 RD 만들기 (Create re-evaluation RD)
Import the new RD into MIM
Command line
bat
RD_Reevaluation.exe --dose 30 --unit Gy --out D:\out D:\RD1.dcm D:\RD_folder
Option	Description
inputs	One or more RD files or folders
--dose	Dose to subtract (required)
--unit	Gy (default) or cGy
--out	Output folder (required)
--keep-dvh	Keep the stored DVH

You can also run the script directly with Python:

bash
pip install -r requirements.txt
python rd_reevaluation.py            # GUI
python rd_reevaluation.py --dose 3000 --unit cGy --out out RD.dcm
Building the portable Windows executable

Requirements: Windows with Python 3.9+ from python.org, with "Add python.exe to PATH" and "tcl/tk" checked during installation.

Run build_windows.bat
The script creates a clean virtual environment (.buildenv), installs pydicom, numpy and pyinstaller, and builds from RD_Reevaluation.spec
The result is dist\RD_Reevaluation.exe, a single file that runs on PCs without Python
Limitations
Only absolute-dose RDs (DoseUnits = GY) are supported; RELATIVE RDs are rejected
Unsigned pixel data only; big-endian files are not supported (compressed files are decompressed)
Precision is limited to the original DoseGridScaling step (rounding)
Disclaimer

This software is not a medical device and has not been clinically validated. Before using results clinically, compare dose values between the original and the new RD at several points in your treatment planning system. The user is responsible for all clinical decisions.

한국어

기존 RTDOSE(RD) DICOM 파일(예: MIM에서 export한 RD)의 모든 복셀에서 사용자가 지정한 선량을 빼서 재평가용 RD를 새로 만드는 포터블 프로그램입니다.

새 선량 = max(기존 선량 − 절삭 선량, 0)

예: 30 Gy를 절삭하면 50 Gy는 20 Gy, 20 Gy는 0 Gy가 됩니다.

기능
선량 격자 전체에서 Gy 또는 cGy 단위로 선량을 뺌. 0 미만은 0으로 처리
Series Description 앞에 Reevaluation_ 추가 (예: MIM Sum Dose → Reevaluation_MIM Sum Dose)
그 외 정보는 원본과 동일하게 유지: 환자 정보, Study Instance UID, Frame of Reference UID, 격자 위치와 간격, DoseGridScaling, 참조 RT Plan 등
RD 파일 여러 개 또는 폴더 단위 일괄 처리
파일마다 원본과 새 파일의 최대선량 표시
원본 파일은 수정하지 않고, 저장 폴더에 Reevaluation_원본파일명.dcm으로 새 파일 생성
GUI(더블클릭)와 명령줄 모두 지원
선량 외에 바뀌는 항목
항목	처리	이유
SOP Instance UID / Series Instance UID	새로 발급	원본과 같으면 MIM이 같은 객체로 보고 무시하거나 덮어쓸 수 있음. 새 RD는 같은 환자, 같은 Study 아래 별도 시리즈로 들어감
저장된 DVH (DVHSequence)	기본 삭제	바뀐 선량과 맞지 않음. MIM이 다시 계산함. 옵션으로 유지 가능
절삭과 스케일의 차이

이 프로그램은 선량을 일정량 빼는(절삭) 방식이며, 선량에 배율을 곱하는(스케일) 방식이 아닙니다. 스케일은 선량 분포의 모양을 유지하지만, 절삭은 절삭값보다 낮은 영역이 모두 0이 되고 남은 고선량 영역의 모양이 바뀝니다.

기존 선량	스케일 ×0.4	30 Gy 절삭
50 Gy	20 Gy	20 Gy
30 Gy	12 Gy	0 Gy
20 Gy	8 Gy	0 Gy

참고: 분할 횟수가 다른 치료끼리 물리선량(Gy)을 그대로 빼는 것은 생물학적으로 동등하지 않습니다. 필요하면 EQD2 환산을 고려하세요.

사용법
GUI
RD_Reevaluation.exe 실행
파일 추가 또는 폴더 추가로 RD 선택
절삭 선량 입력, 단위(Gy / cGy) 선택
저장 폴더 확인 후 재평가 RD 만들기 클릭
생성된 RD를 MIM에 import
명령줄
bat
RD_Reevaluation.exe --dose 30 --unit Gy --out D:\out D:\RD1.dcm D:\RD_folder
옵션	설명
inputs	RD 파일 또는 폴더 (여러 개 가능)
--dose	절삭할 선량 (필수)
--unit	Gy (기본) 또는 cGy
--out	저장 폴더 (필수)
--keep-dvh	저장된 DVH 유지

Python으로 스크립트를 직접 실행할 수도 있습니다.

bash
pip install -r requirements.txt
python rd_reevaluation.py            # GUI
python rd_reevaluation.py --dose 3000 --unit cGy --out out RD.dcm
Windows 포터블 exe 만들기

준비: python.org에서 받은 Python 3.9 이상. 설치할 때 "Add python.exe to PATH"와 "tcl/tk"에 체크합니다.

build_windows.bat 실행
깨끗한 가상환경(.buildenv)을 만들고 pydicom, numpy, pyinstaller를 설치한 뒤 RD_Reevaluation.spec으로 빌드합니다
dist\RD_Reevaluation.exe가 생성됩니다. 이 파일 하나로 Python이 없는 PC에서도 실행됩니다
제한 사항
절대선량 RD(DoseUnits = GY)만 지원. RELATIVE RD는 처리하지 않음
Unsigned 픽셀 데이터만 지원. Big Endian 파일은 지원하지 않음 (압축 파일은 압축 해제 후 처리)
정밀도는 원본 DoseGridScaling 단위로 반올림됨
면책 조항

이 소프트웨어는 의료기기가 아니며 임상적으로 검증되지 않았습니다. 결과를 임상에 사용하기 전에 치료계획 시스템에서 원본과 새 RD의 선량을 여러 지점에서 비교해 확인하세요. 모든 임상적 판단의 책임은 사용자에게 있습니다.

Project structure / 파일 구성
rd_reevaluation.py      Main program (GUI + CLI) / 프로그램 본체
RD_Reevaluation.spec    PyInstaller build spec / 빌드 설정
build_windows.bat       Windows exe build script / exe 빌드 스크립트
requirements.txt        Python dependencies / 필요 패키지
