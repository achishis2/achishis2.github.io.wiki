grep 으로 문자열을 찾으면, 그 결과가 화면으로 출력되는데, 그냥 눈으로 보는 것에 그치는 것이 아니라, [재지향(Redirection)](http://mwultong.blogspot.com/2006/07/redirection-piping.html)을 사용하여 결과를 다시 파일로 저장한 후 다른 작업에 사용하는 것이 보통입니다.

예를 들어

    grep -n 맹구 *.txt

라는 명령의 출력 결과를 out.txt 라는 파일로 저장하려면

    grep -n 맹구 *.txt > out.txt

이렇게 하면 됩니다.