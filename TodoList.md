```
    // temp

    @main {
        @todolist {
            @model {
                @todo {
                    @title,
                    @content,
                    @start,
                    @end,
                    @complete,
                }
            }
            @view {
                @index,
                @many{
                    @delete,
                    @complete,
                }
                @insert {
                    @todo
                },
                @one {
                    @delete {
                        @by { 
                            @id
                        }
                    },
                    @update {
                        @title,
                        @content,
                        @start,
                        @end,
                        @complete,

                    }
                }
                
            }
            @service {
                @insert {
                    @todo
                },
                @update {
                    @todo
                },
                @delete {
                    @todo {
                        @by {
                            @id
                        }
                    }
                }
                @select {
                    @many -> @todolist
                    @one -> @todo
                }
            }
            @controller {
                @insert,
                @update,
                @delete,
                @select {
                    @many,
                    @one,
                }
            }
            @dependency {
                @springboot,
                @thymeleaf,
                @lombok,
                @web,
                @devtools,
                @mysql,
            }
            @build {
                @gradle
            }
        }
    }
```

```
// optimize
@main {
    @todolist {
        @model {
            @todo { @title, @content, @start, @end, @complete }
        }
        @view {
            @index
            @many { @delete, @complete }
            @insert { @todo }
            @one {
                @delete { @by { @id } }
                @update { @title, @content, @start, @end, @complete }
            }
        }
        @service {
            @insert { @todo }
            @update { @todo }
            @delete { @todo { @by { @id } } }
            @select {
                @many -> @todolist
                @one -> @todo
            }
        }
        @controller {
            @insert, @update, @delete, @select { @many, @one }
        }
        @dependency {
            @springboot, @thymeleaf, @lombok, @web, @devtools, @mysql
        }
        @build { @gradle }
    }
}
```

<div>
Think of this TodoList blueprint like a well-organized digital notebook for your daily tasks. At the very center is the task card itself, which holds a title, extra details, a start time, an end time, and a checkmark showing whether you finished it. Each card can be added, edited, checked off, or tossed out whenever your plans change.

To make that notebook work smoothly on the web, the design splits responsibilities across helpful helpers just like a small team. The screen layer is what you actually see and tap on, such as the main page, the full task list where you can check items off or remove them, a form to write a new task, and a single-task view for editing details or deleting one specific item by its number. Behind the scenes, the traffic manager receives your clicks and requests, while the worker behind the counter handles the real rules like saving a new task, updating text, finding one item or the whole list, and deleting a task by its ID.

Finally, the toolbox and workbench parts of the plan describe how the project is put together and stored. Gradle acts like the workshop that packs all the building blocks together, while tools like Spring Boot, Thymeleaf, Lombok, and the web module give the app its structure, web pages, and shortcut helpers, alongside a MySQL filing cabinet so your tasks stay saved even after you close the app.
</div>

<div>
이 TodoList 설계도를 매일 쓰는 할 일들을 깔끔하게 정리해 둔 디지털 노트라고 생각해 보세요. 그 중심에는 할 일 카드 자체가 자리 잡고 있으며, 카드 안에는 제목, 세부 내용, 시작 시간, 종료 시간, 그리고 완료 여부를 나타내는 체크 표시가 들어갑니다. 일정이 바뀔 때마다 각 카드를 추가하거나, 수정하거나, 완료 표시를 하거나, 지워 버릴 수 있습니다.

이 노트가 웹에서 매끄럽게 동작하도록, 설계는 마치 작은 팀처럼 각자의 역할에 따라 책임을 나눕니다. 화면 계층은 사용자가 실제로 보고 누르는 영역으로, 메인 페이지, 항목을 완료 처리하거나 지울 수 있는 전체 할 일 목록, 새 할 일을 적는 입력 폼, 그리고 세부 내용을 고치거나 번호(ID)로 특정 항목 하나를 삭제하는 단건 상세 화면 등을 포함합니다. 보이지 않는 뒤편에서는 길잡이(컨트롤러)가 사용자의 클릭과 요청을 받아 주고, 카운터 뒤의 일꾼(서비스)이 새 할 일 저장, 내용 수정, 한 건 또는 전체 목록 조회, ID 기준 삭제 같은 실제 처리 규칙을 담당합니다.

마지막으로 설계의 도구함과 작업대 부분은 프로젝트가 어떻게 조립되고 저장되는지를 설명합니다. Gradle은 이 구성 요소들을 하나로 묶어 주는 작업장 역할을 하며, Spring Boot, Thymeleaf, Lombok, 웹 모듈 같은 도구들은 앱의 뼈대와 웹 화면, 편리한 보조 기능을 제공합니다. 여기에 MySQL이라는 서류함이 함께 있어 앱을 끈 뒤에도 할 일이 그대로 보관됩니다.
</div>