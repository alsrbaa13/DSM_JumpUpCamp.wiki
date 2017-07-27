우선 Make와 Makefile를 찾아본 이유는 유명한 선생님이 주신 GPIO코드에 궁금한 것이 있었다. 
그래서 그것을 찾던 도중에 Make로 컴파일을 하는데 Make를 선생님의 위키를 통해서 처음으로 했던 거였기에 Make에 대해서 알고싶었다.

우리는 평소에 GCC를 이용해서 컴파일을 하는데 그것이 하나 두 개정도의 코드라면 괜찮지만 10개, 100개만 되어도 GCC명령어의 길이가 무수히 길어지기에 그것을 줄이고자 Make를 통해서 컴파일을 하는 것이다. 매크로와 같다고 볼 수 있다. 
Make를 할 때 어떤 파일들을 컴파일하고 실행파일을 어디에 저장하고 이런 정보를 담은 것이 Makefile이다. 

    
    CC = avr-gcc // 사용할 컴파일러 
    AR = avr-ar  // 검색결과 뭔가 보조하는 툴로보인다 "http://ccrma.stanford.edu/planetccrma/man/man1/avr-ar.1.html"

    MCU:=atmega32u4 // 마이크로프로세서 종류
    F_CPU:=16000000 // 16MHZ 클럭 

    AVRDUDE_PROGRAMMER := avrisp2 // 프로그래머 종류 isp
    AVRDUDE_PORT := /dev/ttyUSB0 // 포트 장소

    TARGETNAME = ex1_2 // 컴파일 할 대상
    SRC = $(TARGETNAME).c // 소스라는 뜻 같다
    # Flags for the linker and the compiler // 링커와 컴파일러에게 주는 플래그 하지만 뭔지는 잘 모르겠다.
    COMMON_FLAGS = -DF_CPU=$(F_CPU) -mmcu=$(MCU) 
    COMMON_FLAGS += -g -Os -Wall -funsigned-char -funsigned-bitfields -fpack-struct -fshort-enums
    COMMON_FLAGS += -ffunction-sections -fdata-sections -Wl,--gc-sections
    COMMON_FLAGS += -Wl,--relax -mcall-prologues
    CFLAGS = $(COMMON_FLAGS) -std=gnu99 -Wstrict-prototypes
    
    OBJ = $(SRC:.c=.o) // 소스를 컴파일하고난 오브젝트 파일을 선언함

    .SUFFIXES: .elf .hex .dis // 만들어질 확장자 규칙
    
     // 포니라는 규칙은 가상의 대상을 만들어서 지정한다. 
     // 쓰는 이유는 이름이 같은 파일간의 충돌 방지와 성능향상에있다고한다.
    .PHONY: all  // 모든 가짜파일은 .dis와 .hex를 만든다?
    all: $(TARGETNAME).dis $(TARGETNAME).hex
	    avr-size $(TARGETNAME).elf
  
    .PHONY: upload
    upload: $(TARGETNAME).dis $(TARGETNAME).hex
        	avrdude -F -p $(MCU) -P $(AVRDUDE_PORT) -c $(AVRDUDE_PROGRAMMER) -v -v -U flash:w:$(TARGETNAME).hex
        	avr-size $(TARGETNAME).elf
 
    .PHONY: clean //타겟이름의 .hex .elf .a .dis를 다 지움
    clean:
	    $(RM) $(TARGETNAME).hex $(TARGETNAME).elf $(TARGETNAME).a $(TARGETNAME).dis $(OBJ)
 
    # implicit rules // 암시적 규칙
    .elf.hex:  // 무언가 옵션을 주었음
	    avr-objcopy -O ihex -R .eeprom $< $@
 
    # explicit rules //명백한 규칙?
    $(TARGETNAME).elf: $(TARGETNAME).a($(OBJ))
	    $(LINK.o) $(COMMON_FLAGS) $(TARGETNAME).a $(LOADLIBES) $(LDLIBS) -o $@
 
    $(TARGETNAME).dis: $(TARGETNAME).elf
	    avr-objdump -S $< > $@


간단하게 Makefile를 정리해봤는데 나의 의문은 ex1_1.c파일을 합치는데 저 이름이 들가지 않는다. 그래서 뭔가 이상한 것같다. 매크로라면 1_까지나 1_1부터해서 1_2로 늘려도되는데 구지 1_2를 선언해두었꼬 1_1은 보이지가 않는 것이다. 의문에대해서는 알지못했지만 그래도 Make와 Makefile에 대해서 확실히 알고 Makefile문법을 알게됨
해결: 그냥 1_1로 바꾸면 된다.

추가내용: 결과물 : 재료들 
           tab 만드는 방법 
all:최종결과물
Clean 컴파일 후 지우는 것
CC 사용할 컴파일러 
CFLAGS 등을 알게되었다.

