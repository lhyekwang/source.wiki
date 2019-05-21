우리는 웹페이지에서 정보를 얻기위해 다양한 기기를 사용한다. 정보를 얻기위한 다양한 기기의 사용을 쉽게 하기위해 W3C에서는 표준의 개발을 권고하고 있다.
표준에 맞춘 개발은 다양한 기기의 사용을 용이하게 하여 마우스가 없는 사용자들 또는 시각이 불편한 사용자들에게 보조기기를 통해 웹페이지의 정보 전달에 기여하고 있다. 이는 ajax, html5 또는 Javascript 를 이용해 표준에 따른 개발을 할수 있어 보다 많은 사람들에게 웹페이지의 정보를 좀더 쉽게 전달 할 수 있다.

WAI-ARIA 가 제공하고 있는것들
- menu, treeitem, slider, progressmeter 같은 위젯형태 설명가능
- 웹페이지에서의 heading, 영역(section, article), 데이타테이블 인식하여 설명가능
- 체크여부(checked)와 팝업보유여부(haspopup)안내
- 라이브로 데이타를 받는영역에 대한 설명과 라이브중단을 알리는 알럿창제공
- 드래그앤드롭을 설명 가능
위의 각객체 및 이벤트에 대한 키보드 탐색기능을 제공함.

EXAMPLE 1
<li role="menuitem">Open file…</li>

EXAMPLE 2
<li role="menuitemcheckbox" aria-checked="true">Sort by Last Modified</li>

EXAMPLE 3
[aria-checked="true"] { font-weight: bold; }
[aria-checked="true"]::before { background-image: url(checked.gif); }

EXAMPLE 4
<li role="menuitemcheckbox" aria-checked="true">
  <img src="checked.gif" role="presentation" alt="">
  <!-- note: additional scripts required to toggle image source -->
  Sort by Last Modified
</li>



