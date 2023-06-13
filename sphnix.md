## sphinx
- document generator

## install
- (pip) pip install sphinx
- (pdm) pdm add sphinx

## quickstart
- **config**: `pdm run sphinx-quickstart docs`
    - 최상위 프로젝트에서 실행
    - docs 포털 내 sphinx source, build 폴더 등 관련 실행파일 생성

- **create**: `pdm run sphinx-apidoc -o docs/source . -e`
    - python 소스 파일(패키지, 모듈)로 부터 document generation
    - 소스 내 docstring(주석) 내용을 읽어서 문서화 하는 것으로 docstring 작성 규칙에 따라 주석을 작성해야 함.
    - 이를 위해서는 conf.py 파일 수정 필요
        ```
        import sys, os
        # sys.path.append(os.path.abspath('sphinxext'))
        sys.path.insert(0, os.path.abspath('../../../'))

        extensions = ['sphinx.ext.autodoc']
        ```
    > `usage: sphinx-apidoc [OPTIONS] -o <OUTPUT_PATH> <MODULE_PATH> [EXCLUDE_PATTERN, ...]`

- **build**: `pdm run sphinx-build docs/source docs/build/html`
    - sphinx source(.rst, .md 등) 파일을 읽어서 html(default) 등 다양한 형태 문서파일로 전환
    > `usage: sphinx-build [OPTIONS] SOURCEDIR OUTPUTDIR [FILENAMES...]`
    > ※ make html로 실행해도 됨

## markdown 사용
- recommonmark 라이브러리 설치
    - `pdm add myst_parser`
- conf.py 수정
    - `extensions = ['myst_parser']`
- index.rst 수정
    - markdown 명 추가

## theme
- readthedocs theme 적용
    - theme 설치
        > `pdm add sphinx_rtd_theme`
    - conf.py 파일 수정
        > `html_theme = 'sphinx_rtd_theme'`

## Error
- `WARNING: invalid signature for automodule`
    > 프로젝트 또는 패키지명에 '-'(대시) 이 존재하는 경우
- `ERROR: Theme error`
    > sphinx 7.x에서 rth_theme 오류 발생, 오류 패치 전까지 하위 버전 활용 (6.x)
- `ERROR: no module`
    - conf.py 파일 수정
        ```
        import sys, os
        # sys.path.append(os.path.abspath('sphinxext'))
        sys.path.insert(0, os.path.abspath('../../../'))
        ```

