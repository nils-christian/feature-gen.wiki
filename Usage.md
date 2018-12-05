Additional to this Wiki entry, please consult also the project's [JavaDoc](https://www.javadoc.io/doc/de.rhocas.featuregen/featuregen-annotation-processor).

# General Approach

The general approach of _feature-gen_ is as following. We are using Xtend's active annotations to parse the model files from your FeatureIDE project and to generate all required classes to actually use the feature model in your application. You therefore usually have one Xtend class annotated with *FeatureIDEFeatures* (referencing the feature file) and multiple Xtend classes annotated with *FeatureIDEVariant* (referencing the configuration files).

# Features

If you do not specify any parameters, feature-gen assumes that your feature model is located in a file named *model.xml* next to the annotated class.

    @FeatureIDEFeatures
    class Features {   
    }

If this is not the case, you can specify the path with the *value* parameter of the annotation. If you do not use a slash, it is assumed that the path is relative to the annotated class. If you do use a slash, it is assumed that the path is relative to the containing source folder. 

    @FeatureIDEFeatures('/path/to/model/file.xml')
    class Features {   
    }

***
**Please note:** Due to restrictions of the active annotations, the file **must** be contained in the same project and the same source folder as the annotated class.
***

Per default, the generated features will have the suffix *_FEATURE*. You can overwrite this behavior by specifying the parameters *prefix* and/or *suffix*.

    @FeatureIDEFeatures(prefix='PREFIX_', suffix='_SUFFIX')
    class Features {   
    }



# Variants