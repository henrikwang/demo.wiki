public Stream<PageMenu> flattened(){
        return Stream.concat(
                Stream.of(this),
                children.stream().flatMap(PageMenu::flattened));
    }