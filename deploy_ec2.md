# EC2 배포 빠른 실행 가이드

## 1) EC2 접속 후 기본 패키지 설치
```bash
sudo apt update
sudo apt install -y python3-venv python3-pip git
```

## 2) 저장소 받기
```bash
git clone <YOUR_GITHUB_REPO_URL>
cd <YOUR_REPO_NAME>
```

## 3) 가상환경 및 패키지 설치
```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

## 4) Streamlit 실행
```bash
python3 -m streamlit run app.py
```

`.streamlit/config.toml` 에서 아래 설정이 이미 들어 있습니다.
- headless = true
- address = "0.0.0.0"
- port = 8501
- logger.level = "debug"

## 5) 접속 주소
```text
http://EC2_PUBLIC_IP:8501
```

## 6) 안 열리면 확인할 것
- Security Group 인바운드 규칙에 Custom TCP 8501 추가
- EC2가 실행 중인지 확인
- SSH 세션에서 Streamlit 프로세스가 살아 있는지 확인
