# PDF 준비 스니펫

전제: `python3`에 PyMuPDF(`fitz`)가 설치되어 있어야 한다. 없으면 `python3 -m pip install pymupdf` (사용자 환경 변경이므로 필요하면 먼저 확인).

## 페이지 점검 + 150 dpi PNG 렌더링

```python
# render_pdf.py <pdf_path> <out_dir>
import sys, os
import fitz

pdf_path, out_dir = sys.argv[1], sys.argv[2]
os.makedirs(out_dir, exist_ok=True)

doc = fitz.open(pdf_path)
print(f"pages={len(doc)}")
for i, page in enumerate(doc, 1):
    text = page.get_text()
    print(f"page {i}: text_chars={len(text)} size={page.rect.width:.0f}x{page.rect.height:.0f}")
    pix = page.get_pixmap(dpi=150)
    out = os.path.join(out_dir, f"pdf_page_{i}.png")
    pix.save(out)
    print(f"  saved {out} ({pix.width}x{pix.height})")
```

- 렌더링 위치는 `reviews_<tag>_r<N>/` 안.
- 워커 spec에는 생성된 `pdf_page_*.png` 경로를 모두 나열한다.
- 페이지가 많으면 전체 렌더링 후 워커가 나눠 맡거나, 페이지 범위를 spec에 명시해 나눈다.
- 글자 크기 추정이 필요하면 `pdftotext -bbox`를 보조로 쓸 수 있지만, 최종 판단은 PNG 열람 기준이다.

## Figma Slides 등 외부 원본 (선택)

1. 슬라이드/PDF를 원본 앱에서 PDF로 export (원본 파일은 수정하지 않는다).
2. 조각 PDF가 여러 개면 병합:

```sh
pdfunite part1.pdf part2.pdf merged.pdf
```

3. `render_pdf.py`로 `reviews_<tag>_r<N>/`에 150 dpi PNG 생성.
4. 병합본 경로와 원본 export 출처를 spec의 "검토 대상" 절에 기록.

## 렌더링 점검 체크

- [ ] `pdf_page_1.png` … 모든 페이지 파일이 실제로 생성됐는지 크기 확인
- [ ] 텍스트 길이가 0에 가까운 페이지(이미지 전용/글꼴 깨짐) 표시
- [ ] 다음 라운드에서는 **새 디렉터리**(`reviews_<tag>_r2/`)에 다시 렌더링
