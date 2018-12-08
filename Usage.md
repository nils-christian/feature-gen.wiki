Additional to this Wiki entry, please consult also the project's [JavaDoc](https://www.javadoc.io/doc/de.rhocas.featuregen/featuregen-annotation-processor).

# General Approach

The general approach of _feature-gen_ is as following. We are using Xtend's active annotations to parse the model files from your FeatureIDE project and to generate all required classes to actually use the feature model in your application. You therefore usually have one Xtend class annotated with *FeatureIDEFeatures* (referencing the feature file) and multiple Xtend classes annotated with *FeatureIDEVariant* (referencing the configuration files).

In order to use feature-gen in your project, simply add the Maven dependency to your pom.xml. The library requires Java 8 and Xtend 2.14 or newer.

    <dependency>
	    <groupId>de.rhocas.featuregen</groupId>
	    <artifactId>featuregen-annotation-processor</artifactId>
	    <version>1.0.0</version>
    </dependency>

That does not mean that you have to use Xtend throughout in your whole application. We recommend that you create a single (Maven) module for the features and the variants and have only there a dependency to the annotation processor of feature-gen. Keep also in mind that there are no dependencies from the generated classes to feature-gen. You can therefore use the annotation processor with the *provided* scope.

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

*feature-gen* generates the following elements from the annotated class:
* \<RootFeatureName\>Feature: An enumeration containing all features from your feature model.
* \<RootFeatureName\>FeatureCheckService: A service to check whether a given feature is active or not.
* \<RootFeatureName\>SelectedFeatures: An annotation used by the variants.
* \<RootFeatureName\>Variant: A marker interface used by the variants.

The first two elements are the most important ones, as they are the actual API to check the features in your application. You can create new feature check services from a given variant with the static method `of`.

	RootFeatureCheckService featureCheckService = RootFeatureCheckService.of( Variant1.class );

	if ( featureCheckService.isFeatureActive( RootFeature.MY_FEATURE ) ) {
	   ...
	}

You can also create a check service without any features by using the static method `empty`. Such a service will always return *false* to calls to *isFeatureActive*. This is useful if your application has some baseline functionality that can be used without any variation.

	RootFeatureCheckService featureCheckService = RootFeatureCheckService.empty( );

Note that the feature check services, once created, are immutable and thus inherent thread safe.

# Variants

If you do not specify any parameters, feature-gen assumes that the configuration model for your variant is located in a xml file with the same name as the annotated class next to it. However, you **must** always specify the *featuresClass* value. This class must point to the class that is annotated with *FeatureIDEFeatures*. Following variant would expect a file named *Variant1.xml* next to the class.

    @FeatureIDEVariant(featuresClass=Features)
    class Variant1 {   
    }

If this is not the case, you can specify the path with the *value* parameter of the annotation. If you do not use a slash, it is assumed that the path is relative to the annotated class. If you do use a slash, it is assumed that the path is relative to the containing source folder. 

    @FeatureIDEVariant(featuresClass=Features, value='/path/to/model/file.xml')
    class Variant1{   
    }

***
**Please note:** Due to restrictions of the active annotations, the file **must** be contained in the same project and the same source folder as the annotated class.
***

*feature-gen* adds everything to the class so that it can be used to create a new feature check service.

	RootFeatureCheckService featureCheckService = RootFeatureCheckService.of( Variant1.class );