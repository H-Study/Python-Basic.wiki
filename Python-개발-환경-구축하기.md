# Python 개발 환경 구축하기
feat. [pyenv](https://github.com/pyenv/pyenv) & [virtualenv](https://virtualenv.pypa.io/en/stable/)

이 위키는 mac 을 기준으로 작성되었습니다. ~왜냐면 내가 맥만 쓰고 있어서~

우선 아래와 같은 순서로 개발 환경을 구축한다.
1. python 설치 feat. pyenv
1. pyenv 사용 방법
1. virtualenv 설치
1. virtualenv 사용 방법
1. autoenv 설치

## python 설치 feat. pyenv

mac 에는 이미 파이썬이 설치되어 있습니다. 2.x 버전으로...

node 처럼 파이썬도 버전별로 설치할 필요성이 있는데, 버전관리가 귀찮지 않겠습니까. 역시나... node version 관리에 `nvm` 이 있다면 파이썬에는 `pyenv` 가 있습니다. `pyenv` 를 통해 파이썬 버전관리를 해보도록 합시다.

`homebrew` 를 사용한다면, 아래와 같이 `pyenv`를 설치합니다.

```
> brew install pyenv
```

뭔가 설치가 안된다 싶으면 `brew update`를 하고 다시 해봅시다.

homebrew 안쓰면 [링크](https://github.com/pyenv/pyenv#installation)를 따라가서 적절한 방법을 찾아 적절하게 설치합니다. ~저라면 그냥 homebrew 설치합니다. 어차피 여기저기 많이 씀.~

`pyenv --version` 으로 설치 잘 되었는지 확인해 봅니다. 버전이 잘 찍힌다면, path 셋팅을 합니다.

```
# PYENV_ROOT 환경 변수 추가
> echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
> echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile

# pyenv init
> echo 'eval "$(pyenv init -)"' >> ~/.bash_profile
```

새 shell 을 열어봅니다.(source 를 사용해도 될거 같은데, 이 경우 pyenv init 이 잘 적용이 안됨)

`bash` 말고 다른 shell 을 사용하는 경우, `.bash_profile` 가 아닌 해당 shell 의 설정 파일(`.zshrc`, `.bashrc` 등등)에 넣어줍니다.

pyenv init 이 하는 일은 다음 [링크](https://github.com/pyenv/pyenv#advanced-configuration)를 참고합니다.

## pyenv 사용방법

기본 명령어들은 ```pyenv --help``` 를 보고 확인해봅니다.

`pyenv install --list` 으로 설치 가능한 버전 리스트가 나옵니다. 맥에는 2.x 설치가 기본으로 되어 있으니, 2017년 12월 13일 기준 최신 정식버전인 3.6.3 을 설치해 봅니다.
```
> pyenv install 3.6.3
```
`pyenv version` 으로 설치된 버전 리스트를 확인할 수 있습니다. 사용할 버전을 바꾸려면 아래 명령어들을 사용합니다.

* `pyenv shell {버전명}`
* `pyenv local {버전명}`
* `pyenv global {버전명}`

```
> python --version
Python 2.7.10
> pyenv shell 3.6.3
> python --version
Python 3.6.3
```

python 3.6.3 으로 버전이 바뀐걸 확인할 수 있습니다.

## virtualenv 설치
~파이썬이 버전별로 호환도 안되고 읍읍~ 프로젝트별로 파이썬 개발 환경을 분리해줄 필요성이 있습니다. 요떄 사용하는 것이 virtualenv 라는 것인데, 이를 사용하면 프로젝트별 독립적 환경을 만들 수 있습니다.

`pip`로 설치하는 문서가 많은데, 여기서는 `pip` 가 아닌 `homebrew` 로 설치합니다. (취존해줍니다)
또한 pyenv 플러그인인 `pyenv-virtualenv`을 설치합니다. 자세한건 [문서](https://github.com/pyenv/pyenv-virtualenv#pyenv-virtualenv)를 참고합니다.

```
> brew install pyenv-virtualenv
```
설치가 잘 되었으면 이것도 init 을 추가하고 shell 을 다시 열어봅니다.
```
> echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bash_profile
```

## virtualenv 사용 방법

환경을 구성하고자 하는 프로젝트로 이동한 후, 환경파일을 생성합니다.

* `pyenv virtualenv ([target python version]) [environment name]` : create new virtual environment. 파이썬 버전을 생략하는 경우, 현재 활성화된 파이썬 버전으로 환경파일 생성
* `pyenv shell [environment name]` : use virtual environment.
* `pyenv virtualenv` : virtualenv 환경 리스트를 조회
* `pyenv uninstall [environment name]` : virtualenv 환경 삭제

아래 예시를 참고합니다.
* project 디렉토리: __python-basic__ 이고
* 개발 환경명: __py-basic-env-3.6.3__
* python 3.6.3 사용
```
> cd python-basic
> pyenv virtualenv 3.6.3 py-basic-env-3.6.3

# 환경파일 생성 확인
> pyenv virtualenvs
  3.6.3/envs/py-basic-env-3.6.3 (created from /Users/Kimemin/.pyenv/versions/3.6.3)
  py-basic-env-3.6.3 (created from /Users/Kimemin/.pyenv/versions/3.6.3)

# 환경파일 사용
> pyenv shell py-basic-env-3.6.3
```

## autoenv 설치

---
# 참고 문서
* https://tutorial.djangogirls.org/ko/installation/
* https://jiyeonseo.github.io/2016/07/27/install-pyenv/
* https://github.com/pyenv/pyenv#installation
* https://virtualenv.pypa.io/en/stable/installation/
* https://github.com/pyenv/pyenv-virtualenv
* https://ansuchan.com/how-to-set-python-dev-env/