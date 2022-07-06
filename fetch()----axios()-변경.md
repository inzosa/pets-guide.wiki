다른 사람들의 github를 찾아보니 fetch()보단 대부분이 axios()를 선호하는걸 보고 저도 바꿔보려고 합니다.

fetch()
1. url, options이 들어갑니다.
1. body 프로퍼티를 사용합니다.
1. body 부분에 stringify()를 사용해서 변경해줘야 한다.

axios()
1. url이 options 객체안에 들어있기 때문에 options만 사용합니다.
1. data 프로퍼티를 사용합니다.
1. stringify()를 사용안해도 자동으로 변경해준다.

위와같은 이유와 브라우저 호환성도 좀 더 많이 된다고 한다.
알아서 JSON으로 변경해주는 것도 매력적인거 같다.